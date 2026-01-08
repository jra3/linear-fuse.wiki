# Architecture Overview

LinearFS is a FUSE filesystem that exposes Linear.app as editable markdown files, using SQLite as a persistent cache with background sync.

## System Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                           User Space                                 │
│                                                                      │
│  ┌──────────┐     ┌─────────────────────────────────────────────┐   │
│  │  Shell   │     │                  LinearFS                    │   │
│  │  Editor  │────▶│                                              │   │
│  │  Tools   │     │  ┌────────────┐   ┌────────────────────┐    │   │
│  └──────────┘     │  │   FUSE     │   │    Repository      │    │   │
│                   │  │   Nodes    │──▶│    (repo.go)       │    │   │
│                   │  └────────────┘   └─────────┬──────────┘    │   │
│                   │                             │               │   │
│                   │        ┌────────────────────┼───────────┐   │   │
│                   │        │                    ▼           │   │   │
│                   │        │  ┌─────────────────────────┐   │   │   │
│                   │        │  │        SQLite           │   │   │   │
│                   │        │  │      (cache.db)         │   │   │   │
│                   │        │  └─────────────────────────┘   │   │   │
│                   │        │                    ▲           │   │   │
│                   │        │  ┌─────────────────┴───────┐   │   │   │
│                   │        │  │     Sync Worker         │   │   │   │
│                   │        │  │  (background goroutine) │   │   │   │
│                   │        │  └─────────────────────────┘   │   │   │
│                   │        │         Data Layer             │   │   │
│                   │        └────────────────────────────────┘   │   │
│                   │                      │                      │   │
│                   │  ┌───────────────────┼──────────────────┐   │   │
│                   │  │   API Client      │ (mutations only) │   │   │
│                   │  └───────────────────┼──────────────────┘   │   │
│                   └──────────────────────┼──────────────────────┘   │
└──────────────────────────────────────────┼──────────────────────────┘
                                           │ HTTPS/GraphQL
                                           ▼
                              ┌─────────────────────────┐
                              │   Linear GraphQL API    │
                              └─────────────────────────┘
```

## Data Flow Summary

- **Reads**: FUSE Nodes → Repository → SQLite (instant, local)
- **Writes**: FUSE Nodes → API Client → Linear API → Sync Worker → SQLite
- **Background Sync**: Sync Worker polls Linear API every 2 minutes, updates SQLite

## Components

### 1. Entry Point (`cmd/linearfs/`)

CLI using Cobra framework:
- `linearfs mount /path` - Mount filesystem
- `linearfs version` - Show version

### 2. FUSE Layer (`internal/fs/`)

Implements the virtual filesystem using go-fuse/v2.

**Core struct:** `LinearFS` in `linearfs.go`
- Holds Repository reference for data access
- Holds API Client reference for mutations
- Manages kernel cache invalidation
- Starts/stops sync worker

**Node Types:**

| Node | File | Purpose |
|------|------|---------|
| `RootNode` | root.go | Filesystem root |
| `TeamsNode` | teams.go | /teams directory |
| `TeamNode` | teams.go | Single team |
| `IssuesNode` | issues.go | Issues listing |
| `IssueDirectoryNode` | issues.go | Issue container |
| `IssueFileNode` | issues.go | issue.md (read/write) |
| `ErrorFileNode` | issues.go | .error (validation errors) |
| `CommentsNode` | comments.go | Comments directory |
| `CommentNode` | comments.go | Single comment |
| `NewCommentNode` | comments.go | Write-only trigger |
| `DocsNode` | documents.go | Documents directory |
| `DocumentFileNode` | documents.go | Single document |
| `LabelsNode` | labels.go | Labels directory |
| `ProjectsNode` | projects.go | Projects listing |
| `CyclesNode` | cycles.go | Cycles/sprints |
| `InitiativesNode` | initiatives.go | Initiatives |
| `FilteredIssuesNode` | filter.go | Filtered views (by/) |
| `AttachmentsNode` | attachments.go | Embedded files directory |
| `EmbeddedFileNode` | attachments.go | Lazy-fetch file content |

### 3. Repository Layer (`internal/repo/`)

Abstracts data access with ~50 methods.

**Interface:** `Repository` in `repo.go`
```go
type Repository interface {
    GetTeams(ctx) ([]api.Team, error)
    GetTeamIssues(ctx, teamID) ([]api.Issue, error)
    GetIssueByIdentifier(ctx, identifier) (*api.Issue, error)
    // ... ~50 more methods
}
```

**Implementations:**
- `SQLiteRepository` (`sqlite.go`) - Production, reads from SQLite
- `MockRepository` (`mock.go`) - Testing, in-memory data

The SQLite repository also holds an API client for on-demand fetching of data not yet synced (e.g., comments, documents).

### 4. Database Layer (`internal/db/`)

SQLite storage with sqlc-generated queries.

**Files:**
- `schema.sql` - Table definitions (issues, teams, users, etc.)
- `queries.sql` - CRUD queries for sqlc
- `store.go` - Database connection and helpers
- `convert.go` - API types ↔ DB types conversion

**Key tables:** issues, teams, users, states, labels, cycles, projects, comments, documents, initiatives

**Features:**
- WAL mode for concurrent access
- Proper timestamp formatting via `_time_format=sqlite`

### 5. Sync Worker (`internal/sync/`)

Background goroutine that keeps SQLite in sync with Linear.

**Behavior:**
- Runs every 2 minutes
- Fetches all teams, users, initiatives
- For each team: fetches issues, states, labels, cycles, projects
- Uses `updatedAt` filter for incremental sync after first run
- Logs sync progress to stderr

### 6. API Client (`internal/api/`)

GraphQL client for Linear API.

**Files:**
- `client.go` - HTTP client with rate limiting
- `types.go` - Data structures mirroring Linear schema
- `queries.go` - GraphQL queries with fragments
- `stats.go` - Per-operation call tracking (see [[API Stats]])

**Usage:**
- Sync worker uses it for bulk reads
- FUSE nodes use it directly for mutations (create, update, delete)
- Repository uses it for on-demand fetching

**Graceful Shutdown:**
The client has a `Close()` method that stops the stats logger goroutine. This is called automatically when `LinearFS.Close()` is called on unmount.

### 7. Marshal Layer (`internal/marshal/`)

Converts between markdown and API types.

**Functions:**
- `IssueToMarkdown()` - API Issue → markdown with YAML frontmatter
- `MarkdownToIssueUpdate()` - Edited markdown → change map

## Directory Structure

```
/mnt/linear/
├── README.md                    # Virtual documentation
├── teams/{KEY}/
│   ├── team.md                  # Team info (read-only)
│   ├── states.md                # Workflow states (read-only)
│   ├── labels.md                # Available labels (read-only)
│   ├── issues/{ID}/
│   │   ├── issue.md             # Issue content (read/write, links in frontmatter)
│   │   ├── comments/
│   │   │   ├── _create           # Write-only: create comment
│   │   │   └── {id}.md          # Existing comments (read/write)
│   │   ├── docs/
│   │   │   └── {slug}.md        # Documents (read/write)
│   │   ├── attachments/         # Embedded files (read-only, lazy-fetch)
│   │   │   └── {filename}       # Downloaded on first read
│   │   ├── children/            # Sub-issue symlinks
│   │   └── .error               # Last validation error (read-only)
│   ├── by/
│   │   ├── status/{name}/       # Issues by status
│   │   ├── label/{name}/        # Issues by label
│   │   └── assignee/{name}/     # Issues by assignee (includes "unassigned")
│   ├── projects/{slug}/
│   │   ├── project.md           # Project info (read/write)
│   │   ├── docs/                # Project documents
│   │   ├── updates/             # Status updates
│   │   └── {TEAM-*}             # Issue symlinks
│   └── cycles/
│       ├── current              # Symlink to active cycle
│       └── {name}/              # Sprint issues
├── users/{name}/                # Per-user issue symlinks
├── my/
│   ├── assigned/                # My assigned issues
│   ├── created/                 # My created issues
│   └── active/                  # My active issues
└── initiatives/{slug}/
    ├── initiative.md            # Initiative info
    ├── projects/                # Linked projects
    └── updates/                 # Status updates
```

## Key Design Patterns

### SQLite as Source of Truth

All reads go through SQLite. The sync worker keeps it fresh. This provides:
- Instant reads (no API latency)
- Offline capability (within sync interval)
- Consistent data across views

### Repository Pattern

Decouples FUSE nodes from data storage:
```go
// FUSE node doesn't know about SQLite
issues, err := lfs.repo.GetTeamIssues(ctx, teamID)
```

Enables easy testing with mock repository.

### Stable Inode Generation

FNV-1a hash of entity IDs ensures consistent inodes:
```go
func issueIno(issueID string) uint64 {
    h := fnv.New64a()
    h.Write([]byte(issueID))
    return h.Sum64()
}
```

### Write-Through to API

Writes go directly to Linear API, not SQLite:
1. User edits file
2. FUSE node calls API client
3. API returns success
4. Sync worker eventually updates SQLite
5. Kernel cache invalidated for immediate re-read

### Write-Only Triggers

`_create` files in comments/updates directories:
- Always appear empty (size 0)
- Writing creates new item in Linear
- Content is consumed, not stored

### Validation Errors

Invalid frontmatter values return `EINVAL` and store error details in `.error`:
- Each issue directory has a virtual `.error` file
- Contains detailed error message on write failure
- Cleared on successful write
- Helps LLMs and scripts understand validation failures

## Configuration

API key via `LINEAR_API_KEY` env var or `~/.config/linearfs/config.yaml`:
```yaml
api_key: "lin_api_xxxxx"
```

Database stored at `~/Library/Application Support/linearfs/cache.db` (macOS) or `~/.config/linearfs/cache.db` (Linux).

# Architecture Overview

LinearFS bridges Linux filesystems and Linear's GraphQL API, presenting issues as editable markdown files.

## System Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                         User Space                               │
│  ┌──────────┐    ┌──────────────────────────────────────────┐   │
│  │  Shell   │    │              LinearFS                     │   │
│  │  Editor  │    │  ┌────────┐  ┌───────┐  ┌────────────┐   │   │
│  │  Tools   │───▶│  │  FUSE  │──│ Cache │──│ API Client │   │   │
│  └──────────┘    │  │ Nodes  │  │ Layer │  │            │   │   │
│                  │  └────────┘  └───────┘  └─────┬──────┘   │   │
│                  └───────────────────────────────┼──────────┘   │
└──────────────────────────────────────────────────┼──────────────┘
                                                   │ HTTPS
┌──────────────────────────────────────────────────┼──────────────┐
│                      Internet                    │              │
│                                                  ▼              │
│                            ┌─────────────────────────┐          │
│                            │   Linear GraphQL API    │          │
│                            └─────────────────────────┘          │
└─────────────────────────────────────────────────────────────────┘
```

## Components

### 1. Entry Point (`cmd/linearfs/`)

Minimal CLI using Cobra framework:
- `linearfs mount /path` - Mount filesystem
- `linearfs version` - Show version

### 2. FUSE Layer (`internal/fs/`)

Implements the virtual filesystem using go-fuse/v2.

**Core struct:** `LinearFS` in `linearfs.go`
- Holds API client reference
- Manages 20+ specialized caches
- Provides cache invalidation methods
- Handles kernel cache notifications

**Node Types (16 implementations):**

| Node | File | Purpose |
|------|------|---------|
| `RootNode` | root.go | Filesystem root |
| `TeamsNode` | teams.go | /teams directory |
| `TeamNode` | teams.go | Single team |
| `IssuesNode` | issues.go | Issues listing |
| `IssueDirectoryNode` | issues.go | Issue container |
| `IssueFileNode` | issues.go | issue.md (read/write) |
| `CommentsNode` | comments.go | Comments directory |
| `CommentNode` | comments.go | Single comment |
| `NewCommentNode` | comments.go | Write-only trigger |
| `DocsNode` | docs.go | Documents directory |
| `DocumentFileNode` | docs.go | Single document |
| `LabelsNode` | labels.go | Labels directory |
| `ProjectsNode` | projects.go | Projects listing |
| `CyclesNode` | cycles.go | Cycles/sprints |
| `InitiativesNode` | initiatives.go | Initiatives |
| `FilteredIssuesNode` | by.go | Filtered views |

### 3. API Client (`internal/api/`)

GraphQL client for Linear API.

**Files:**
- `client.go` - HTTP client with rate limiting (2 req/sec, burst 50)
- `types.go` - Data structures mirroring Linear schema
- `queries.go` - GraphQL queries with fragments

**Key features:**
- Automatic pagination for large result sets
- Rate limiting respects Linear's 1,500 req/hour limit
- Configurable endpoint for testing

### 4. Cache Layer (`internal/cache/`)

Generic TTL cache with eviction.

**Features:**
- Type-safe generic `Cache[T]`
- Configurable TTL (default 60s)
- Max entries limit with LRU-like eviction
- Prefix-based bulk deletion
- Background cleanup goroutine

**Caches in LinearFS:**

| Cache | TTL | Purpose |
|-------|-----|---------|
| `teamCache` | 60s | Team list |
| `issueCache` | 60s | Team issues |
| `issueByIdCache` | 60s | Individual issues |
| `filteredIssueCache` | 60s | Status/priority/label views |
| `stateCache` | 600s | Workflow states (rarely change) |
| `labelCache` | 600s | Labels (rarely change) |
| `commentCache` | 60s | Issue comments |
| `documentCache` | 60s | Documents |

### 5. Marshal Layer (`internal/marshal/`)

Converts between markdown and API types.

**Functions:**
- `IssueToMarkdown()` - API Issue → markdown with YAML frontmatter
- `MarkdownToIssueUpdate()` - Edited markdown → change map
- `Parse()` / `Render()` - Generic frontmatter handling

**Issue frontmatter format:**
```yaml
---
identifier: ENG-123      # read-only
title: "Fix bug"         # editable
status: "In Progress"    # editable (resolves to state ID)
assignee: "user@example" # editable (resolves to user ID)
priority: high           # editable: none/low/medium/high/urgent
labels:                  # editable (resolves to label IDs)
  - Bug
  - Backend
due: "2025-01-15"        # editable
estimate: 3              # editable
---
Description here
```

### 6. Config (`internal/config/`)

Configuration loading from file or environment.

**Sources (priority order):**
1. `LINEAR_API_KEY` environment variable
2. `~/.config/linearfs/config.yaml`

**Options:**
```yaml
api_key: "lin_api_xxxxx"
cache:
  ttl: 60s
  max_entries: 10000
```

## Directory Structure

```
/mnt/linear/
├── README.md                    # Virtual documentation
├── teams/{KEY}/
│   ├── team.md                  # Team info (read-only)
│   ├── states.md                # Workflow states (read-only)
│   ├── labels.md                # Available labels (read-only)
│   ├── issues/{ID}/
│   │   ├── issue.md             # Issue content (read/write)
│   │   ├── comments/
│   │   │   ├── new.md           # Write-only: create comment
│   │   │   └── {id}.md          # Existing comments (read/write)
│   │   ├── docs/
│   │   │   └── {slug}.md        # Documents (read/write)
│   │   └── children/            # Sub-issue symlinks
│   ├── by/
│   │   ├── status/{name}/       # Issues by status
│   │   ├── priority/{level}/    # Issues by priority
│   │   ├── assignee/{email}/    # Issues by assignee
│   │   └── label/{name}/        # Issues by label
│   ├── projects/{slug}/
│   │   ├── project.md           # Project info (read/write)
│   │   ├── docs/                # Project documents
│   │   └── updates/             # Status updates
│   └── cycles/{name}/           # Sprint issues
├── users/{name}/                # Per-user issue symlinks
├── my/
│   ├── assigned/                # My assigned issues
│   ├── created/                 # My created issues
│   └── active/                  # My active (non-completed) issues
└── initiatives/{slug}/
    ├── initiative.md            # Initiative info
    ├── projects/                # Linked projects
    └── updates/                 # Status updates
```

## Key Design Patterns

### Singleflight Deduplication

Prevents thundering herd when multiple requests hit the same cache miss:

```go
result, err, _ := lfs.sfGroup.Do(cacheKey, func() (interface{}, error) {
    if cached, ok := lfs.cache.Get(cacheKey); ok {
        return cached, nil  // Double-check after lock
    }
    data, err := lfs.client.Fetch(ctx)
    lfs.cache.Set(cacheKey, data)
    return data, nil
})
```

### Stable Inode Generation

FNV-1a hash of entity IDs ensures consistent inodes across cache cycles:

```go
func issueIno(issueID string) uint64 {
    h := fnv.New64a()
    h.Write([]byte(issueID))
    return h.Sum64()
}
```

### Two-Tier Cache Invalidation

After writes, both caches must be invalidated:

1. **Internal caches:** `lfs.issueCache.Delete(key)`
2. **Kernel caches:** `lfs.server.InodeNotify(ino, 0, -1)`

### Write-Only Triggers

`new.md` files in comments/updates directories:
- Always appear empty (size 0)
- Writing creates new item in Linear
- Content is consumed, not stored

## Source Files

| Path | Lines | Purpose |
|------|-------|---------|
| `cmd/linearfs/main.go` | 16 | Entry point |
| `internal/cmd/mount.go` | 77 | Mount command |
| `internal/fs/linearfs.go` | 1,310 | Core FS + caching |
| `internal/fs/issues.go` | ~600 | Issue nodes |
| `internal/api/client.go` | 1,388 | API client |
| `internal/api/queries.go` | ~500 | GraphQL queries |
| `internal/cache/cache.go` | 144 | TTL cache |
| `internal/marshal/issue.go` | ~300 | Markdown conversion |

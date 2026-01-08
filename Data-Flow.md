# Data Flow

How reads and writes flow through LinearFS.

## Read Flow

When you `cat /mnt/linear/teams/ENG/issues/ENG-123/issue.md`:

```
1. Shell/Editor
   │
   ▼
2. Kernel VFS
   │  open() + read() syscalls
   ▼
3. FUSE Server (userspace)
   │  Dispatches to IssueFileNode
   ▼
4. IssueFileNode.Read()
   │
   ▼
5. Repository.GetIssueByIdentifier()
   │  lfs.repo.GetIssueByIdentifier(ctx, "ENG-123")
   │
   ▼
6. SQLite Query
   │  SELECT * FROM issues WHERE identifier = ?
   │  Instant local lookup
   │
   ▼
7. Marshal to Markdown
   │  marshal.IssueToMarkdown(issue)
   │
   ▼
8. Return to Kernel
   │
   ▼
9. User sees markdown
```

**Key point:** No API calls on reads. All data comes from SQLite.

## Write Flow

When you edit `issue.md` and save:

```
1. Editor saves file
   │
   ▼
2. Kernel VFS
   │  write() + flush() syscalls
   │
   ▼
3. IssueFileNode.Write()
   │  Buffers content in memory
   │
   ▼
4. IssueFileNode.Flush()
   │  Triggered on file close
   │
   ▼
5. Parse Markdown
   │  marshal.MarkdownToIssueUpdate()
   │  Extract frontmatter changes
   │
   ▼
6. Detect Changes
   │  Compare new vs original
   │  Build update map: {title: "New", priority: 2}
   │
   ▼
7. Resolve References
   │  status name → state ID (from SQLite)
   │  assignee email → user ID (from SQLite)
   │  label names → label IDs (from SQLite)
   │
   ▼
8. API Mutation
   │  client.UpdateIssue(issueID, updates)
   │  Direct call to Linear API
   │
   ▼
9. Linear API
   │  Mutation executed, returns updated issue
   │
   ▼
10. Kernel Cache Invalidation
    │  server.InodeNotify(ino, 0, -1)
    │  Forces re-read on next access
    │
    ▼
11. Success
    │  Flush returns nil error
    │
    ▼
12. Background: Sync worker updates SQLite
    │  Next sync cycle picks up changes
```

**Key point:** Writes go directly to API. SQLite is updated by sync worker.

## Validation Error Flow

When a write fails due to invalid frontmatter:

```
1. Editor saves file with invalid data
   │  e.g., status: "Invalid State"
   │
   ▼
2. IssueFileNode.Flush()
   │
   ▼
3. Parse and Validate
   │  marshal.MarkdownToIssueUpdate()
   │  Reference SQLite for valid states/labels
   │
   ▼
4. Validation Fails
   │  State not found in states table
   │
   ▼
5. Store Error
   │  lfs.SetIssueError(issueID, message)
   │  Error includes field name, value, and reason
   │
   ▼
6. Return EINVAL
   │  Flush returns syscall.EINVAL
   │
   ▼
7. User checks error
   │  cat .../issues/ENG-123/.error
   │  Shows: Field: status, Value: "Invalid State", Error: ...
```

**Key point:** Errors are stored in memory and readable via `.error` file. Cleared on successful write.

## Comment Creation Flow

Writing to `_create` (write-only trigger):

```
1. echo "Comment text" > .../comments/_create
   │
   ▼
2. NewCommentNode.Write()
   │  Buffers content
   │
   ▼
3. NewCommentNode.Flush()
   │
   ▼
4. API Create
   │  client.CreateComment(issueID, body)
   │
   ▼
5. Linear API
   │  Returns new comment with ID
   │
   ▼
6. Kernel Cache Invalidation
   │  Parent directory entry invalidated
   │
   ▼
7. New file appears on next ls
   │  Sync worker fetches and caches
```

## Filtered View Flow

Reading `/mnt/linear/teams/ENG/by/status/Todo/`:

```
1. ls /teams/ENG/by/status/Todo/
   │
   ▼
2. FilteredIssuesNode.Readdir()
   │
   ▼
3. Repository.GetTeamIssuesByStateName()
   │
   ▼
4. SQLite Query
   │  SELECT * FROM issues
   │  WHERE team_id = ? AND state_name = ?
   │  Indexed lookup, instant
   │
   ▼
5. Return as symlinks
   │  ENG-123 -> ../../issues/ENG-123
```

**Key point:** Filters use SQLite indexes, no API calls.

## Background Sync Flow

The sync worker runs continuously:

```
Every 2 minutes:
   │
   ▼
1. Fetch teams, users, initiatives
   │  API calls, upsert to SQLite
   │
   ▼
2. For each team:
   │
   ├─▶ Fetch states, labels
   │   Upsert to SQLite
   │
   ├─▶ Fetch cycles, projects
   │   Upsert to SQLite
   │
   └─▶ Fetch issues (paginated)
       │  Uses updatedAt filter for incremental sync
       │  100 issues per page
       │
       ▼
       Upsert to SQLite
```

**First sync:** Full fetch of all data (~30s for large workspaces)
**Subsequent syncs:** Incremental, only changed issues (~2-5s)

## Kernel Cache Behavior

FUSE maintains kernel-level caches:

| Cache Type | Purpose | Invalidation |
|------------|---------|--------------|
| Entry cache | Directory listings | `server.EntryNotify(parent, name)` |
| Attribute cache | File metadata | `server.InodeNotify(ino, 0, 0)` |
| Page cache | File contents | `server.InodeNotify(ino, 0, -1)` |

After writes, LinearFS explicitly invalidates kernel caches to ensure fresh data on next read.

## Data Freshness

| Scenario | Freshness |
|----------|-----------|
| After your own edit | Immediate (kernel cache invalidated) |
| After teammate's edit | Up to 2 minutes (next sync cycle) |
| After restart | Immediate (SQLite persists) |
| Comments/documents | Fetched on-demand from API |

## On-Demand Fetching

Some data is fetched on-demand rather than synced:

- **Comments**: Fetched when you first access an issue's comments/
- **Documents**: Fetched when you first access docs/
- **Project updates**: Fetched when you access updates/
- **Embedded files**: Downloaded from CDN on first read (see below)

These are cached in SQLite after first access and refreshed by the sync worker.

## Embedded File Fetch Flow

When you read a file from `attachments/`:

```
1. cat /teams/ENG/issues/ENG-123/attachments/screenshot.png
   │
   ▼
2. EmbeddedFileNode.Read()
   │
   ▼
3. LinearFS.FetchEmbeddedFile()
   │  Check in-memory cache first
   │
   ▼
4. HTTP GET to Linear CDN
   │  https://uploads.linear.app/...
   │  Authorization header included
   │
   ▼
5. Cache content in memory
   │  For subsequent reads in same session
   │
   ▼
6. Return file bytes
```

**Key points:**
- File metadata (URL, filename, size) synced during background sync
- Actual file content downloaded lazily on first read
- Content cached in memory for the session
- Read-only (cannot upload via filesystem)

## External Link Attachments

External attachments (GitHub PRs, Slack, Figma) are synced as metadata
and displayed in the `links:` section of issue.md frontmatter:

```yaml
links:
  - type: github-pr
    title: "feat: Fix auth"
    url: https://github.com/...
```

These don't require lazy-fetch—they're just URLs stored in SQLite.

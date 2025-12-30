# Caching Strategy

LinearFS uses SQLite as a persistent cache with background sync, plus kernel-level FUSE caches.

## Cache Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                       LinearFS Process                           │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │                         SQLite                              │ │
│  │                       (cache.db)                            │ │
│  │                                                             │ │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐          │ │
│  │  │ issues  │ │ teams   │ │ users   │ │ states  │  ...     │ │
│  │  │  1604   │ │    2    │ │   16    │ │   12    │          │ │
│  │  └─────────┘ └─────────┘ └─────────┘ └─────────┘          │ │
│  │                                                             │ │
│  │  ┌─────────────────────────────────────────────────────┐   │ │
│  │  │              FTS5 Search Index                       │   │ │
│  │  │         (issues_fts - title, description)            │   │ │
│  │  └─────────────────────────────────────────────────────┘   │ │
│  └────────────────────────────────────────────────────────────┘ │
│                              ▲                                   │
│                              │ Sync Worker                       │
│                              │ (every 2 min)                     │
└──────────────────────────────┼───────────────────────────────────┘
                               │
┌──────────────────────────────┼───────────────────────────────────┐
│                        Kernel FUSE                               │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐                │
│  │ Entry Cache │ │ Attr Cache  │ │ Page Cache  │                │
│  │ (dir lists) │ │ (metadata)  │ │ (contents)  │                │
│  └─────────────┘ └─────────────┘ └─────────────┘                │
└──────────────────────────────────────────────────────────────────┘
```

## SQLite Cache

### Tables

| Table | Synced | Indexed By | Purpose |
|-------|--------|------------|---------|
| `issues` | Yes | team_id, state_id, assignee_id, project_id, cycle_id | All issues |
| `teams` | Yes | key | Workspace teams |
| `users` | Yes | email | Workspace members |
| `states` | Yes | team_id, name | Workflow states |
| `labels` | Yes | team_id, name | Issue labels |
| `cycles` | Yes | team_id | Sprints |
| `projects` | Yes | slug_id | Projects |
| `comments` | On-demand | issue_id | Issue comments |
| `documents` | On-demand | issue_id, project_id | Attached docs |
| `initiatives` | Yes | slug_id | Roadmap initiatives |
| `sync_meta` | - | team_id | Sync progress tracking |

### Sync Metadata

The `sync_meta` table tracks sync progress per team:

```sql
CREATE TABLE sync_meta (
    team_id TEXT PRIMARY KEY,
    last_synced_at DATETIME NOT NULL,
    last_issue_updated_at DATETIME,  -- For incremental sync
    issue_count INTEGER
);
```

### Indexes for Filtered Views

SQLite indexes enable instant filtered queries:

```sql
-- Filter by status
CREATE INDEX idx_issues_state ON issues(team_id, state_id);

-- Filter by assignee
CREATE INDEX idx_issues_assignee ON issues(team_id, assignee_id);

-- Filter by project
CREATE INDEX idx_issues_project ON issues(project_id);

-- Filter by cycle
CREATE INDEX idx_issues_cycle ON issues(cycle_id);
```

### Full-Text Search

FTS5 virtual table for instant search:

```sql
CREATE VIRTUAL TABLE issues_fts USING fts5(
    identifier,
    title,
    description,
    content='issues',
    content_rowid='rowid'
);
```

Triggers keep FTS in sync with issues table automatically.

## Sync Worker

### Sync Interval

- **Default**: Every 2 minutes
- **First run**: Full sync of all data
- **Subsequent runs**: Incremental (only issues updated since last sync)

### What Gets Synced

| Data | Frequency | Method |
|------|-----------|--------|
| Teams | Every sync | Full fetch |
| Users | Every sync | Full fetch |
| Initiatives | Every sync | Full fetch |
| States | Every sync | Full fetch per team |
| Labels | Every sync | Full fetch per team |
| Cycles | Every sync | Full fetch per team |
| Projects | Every sync | Full fetch per team |
| Issues | Every sync | Incremental via updatedAt filter |

### Incremental Issue Sync

After first sync, only changed issues are fetched:

```graphql
query TeamIssues($teamId: ID!, $after: String, $updatedAfter: DateTime) {
  team(id: $teamId) {
    issues(
      first: 100
      after: $after
      filter: { updatedAt: { gte: $updatedAfter } }
    ) {
      nodes { ...IssueFields }
      pageInfo { hasNextPage endCursor }
    }
  }
}
```

### On-Demand Data

Some data is fetched when first accessed, not synced:

- **Comments**: Fetched when accessing `issues/{id}/comments/`
- **Documents**: Fetched when accessing `issues/{id}/docs/` or `projects/{slug}/docs/`
- **Project/Initiative updates**: Fetched when accessing `updates/`

Once fetched, stored in SQLite and refreshed on subsequent syncs.

## Kernel FUSE Caches

The Linux/macOS kernel caches FUSE data for performance:

### Entry Cache

- **What**: Directory listings (readdir results)
- **TTL**: 30 seconds (configurable)
- **Invalidation**: `server.EntryNotify(parentIno, childName)`

### Attribute Cache

- **What**: File metadata (size, mtime, permissions)
- **TTL**: 30 seconds (configurable)
- **Invalidation**: `server.InodeNotify(ino, 0, 0)`

### Page Cache

- **What**: File contents
- **TTL**: Until invalidated
- **Invalidation**: `server.InodeNotify(ino, 0, -1)`

### After Writes

LinearFS explicitly invalidates kernel caches after mutations. There are two types of invalidation:

1. **Inode invalidation** - Clears the page cache and attributes for a specific file/directory
2. **Entry invalidation** - Clears a specific name lookup from a directory

**Critical**: For create/delete operations that change directory listings, you must invalidate the **directory inode** (not just the entry). The kernel caches directory listings on the inode, so `EntryNotify` alone won't refresh `readdir` results.

```go
// After updating an issue file
lfs.InvalidateKernelInode(issueIno(issue.ID))

// After creating a document - invalidate directory inode AND entries
lfs.InvalidateKernelInode(docsDirIno(issueID))  // Directory listing cache
lfs.InvalidateKernelEntry(docsDirIno(issueID), "_create")
lfs.InvalidateKernelEntry(docsDirIno(issueID), "new-doc-title.md")

// After deleting a comment - invalidate directory inode AND entry
lfs.InvalidateKernelInode(commentsDirIno(issueID))  // Directory listing cache
lfs.InvalidateKernelEntry(commentsDirIno(issueID), "comment-id.md")
```

### After Deletes

For delete operations, you must:
1. Delete from Linear API
2. Delete from SQLite (so the item is immediately removed from listings)
3. Invalidate the directory inode (so readdir refreshes)
4. Invalidate the entry (so lookups fail fast)

If you only delete from API without SQLite, the item will still appear in the filesystem until the next sync cycle.

## Data Freshness

| Scenario | Latency | Source |
|----------|---------|--------|
| Read issue | <1ms | SQLite |
| Filter by status | <1ms | SQLite index |
| Full-text search | <10ms | SQLite FTS5 |
| After your edit | Immediate | Kernel cache invalidated |
| After teammate edit | Up to 2 min | Next sync cycle |
| After restart | Immediate | SQLite persists |

## Cache Persistence

### Location

- **macOS**: `~/Library/Application Support/linearfs/cache.db`
- **Linux**: `~/.config/linearfs/cache.db`

### WAL Mode

SQLite uses Write-Ahead Logging for concurrent access:

```go
db.Exec("PRAGMA journal_mode=WAL")
```

This allows the sync worker to write while FUSE nodes read.

### Clearing Cache

To force a full re-sync:

```bash
# Stop linearfs
pkill linearfs

# Delete cache
rm ~/Library/Application\ Support/linearfs/cache.db

# Restart
linearfs mount /mnt/linear
```

## Performance Characteristics

### Cold Start

First mount after cache clear:
- Initial sync: 20-60 seconds (depends on workspace size)
- Filesystem usable immediately (shows data as it syncs)

### Warm Start

Mount with existing cache:
- Filesystem usable instantly
- Background sync updates in ~5-15 seconds

### Query Performance

| Query Type | Typical Latency |
|------------|-----------------|
| Get issue by ID | <1ms |
| List team issues | 1-5ms |
| Filter by status | <1ms |
| Filter by assignee | <1ms |
| Full-text search | 1-10ms |
| List comments | 1-2ms (after first fetch) |

## Comparison: Old vs New

| Aspect | Old (In-Memory) | New (SQLite) |
|--------|-----------------|--------------|
| Persistence | Lost on restart | Survives restart |
| Memory usage | Grows with data | Constant (~50MB) |
| Cold start | Slow (full API fetch) | Fast (local read) |
| Search | No | Yes (FTS5) |
| Consistency | 20+ separate caches | Single source of truth |
| Offline | No | Yes (within sync interval) |

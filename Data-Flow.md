# Data Flow

How reads and writes flow through LinearFS.

## Read Flow

When you `cat /mnt/linear/teams/ENG/issues/ENG-123/issue.md`:

```
1. Shell/Tool
   │
   ▼
2. Kernel VFS
   │  open() + read() syscalls
   ▼
3. FUSE Server (userspace)
   │  Dispatches to IssueFileNode
   ▼
4. IssueFileNode.Open() + Read()
   │
   ▼
5. Cache Lookup
   │  lfs.issueByIdCache.Get("ENG-123")
   │
   ├─▶ HIT: Return cached issue
   │
   └─▶ MISS: Continue to API
       │
       ▼
6. Singleflight Deduplication
   │  Prevents duplicate concurrent requests
   │
   ▼
7. API Client
   │  client.GetIssue(ctx, issueID)
   │  Rate-limited HTTP POST
   │
   ▼
8. Linear GraphQL API
   │  Returns JSON response
   │
   ▼
9. Parse + Cache
   │  Store in issueByIdCache
   │
   ▼
10. Marshal to Markdown
    │  IssueToMarkdown(issue)
    │
    ▼
11. Return to Kernel
    │  File contents
    │
    ▼
12. User sees markdown
```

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
   │  status name → state ID
   │  assignee email → user ID
   │  label names → label IDs
   │
   ▼
8. Validate
   │  Check status exists in states.md
   │  Check labels exist in labels.md
   │  Return EINVAL if invalid
   │
   ▼
9. API Update
   │  client.UpdateIssue(issueID, updates)
   │
   ▼
10. Linear API
    │  Mutation executed
    │
    ▼
11. Cache Invalidation
    │  ├── Internal: issueCache.Delete()
    │  │             filteredIssueCache.DeleteByPrefix()
    │  │             issueByIdCache.Delete()
    │  │
    │  └── Kernel:  server.InodeNotify(ino)
    │               server.EntryNotify(parent, name)
    │
    ▼
12. Success
    │  Flush returns nil error
    │
    ▼
13. Next read fetches fresh data
```

## Comment Creation Flow

Writing to `new.md` (write-only trigger):

```
1. echo "Comment text" > .../comments/new.md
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
6. Cache Update
   │  Append to commentCache (if cached)
   │  Or invalidate for fresh fetch
   │
   ▼
7. Kernel Cache Invalidation
   │  Parent directory re-read
   │
   ▼
8. New file appears
   │  001-2025-01-15.md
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
3. Cache Lookup
   │  Key: "filtered:ENG:status:Todo"
   │
   ├─▶ HIT: Return cached list
   │
   └─▶ MISS: Server-side filter
       │
       ▼
4. API Query
   │  client.GetTeamIssuesByStatus(teamID, "Todo")
   │  GraphQL filter: state.name == "Todo"
   │
   ▼
5. Linear API
   │  Returns only matching issues
   │
   ▼
6. Cache + Return
   │  Store in filteredIssueCache
   │  Return as symlinks to issue directories
```

## Cache Invalidation Matrix

What gets invalidated after each operation:

| Operation | Caches Invalidated |
|-----------|-------------------|
| Edit issue.md | issueCache, issueByIdCache, filteredIssueCache (all filters) |
| Create comment | commentCache for that issue |
| Create issue (mkdir) | issueCache for team |
| Archive issue (rmdir) | issueCache, issueByIdCache, all filtered caches |
| Edit project.md | projectCache |
| Create document | documentCache for parent |

## Request Deduplication

Singleflight prevents duplicate API calls:

```
Time    Thread 1              Thread 2              API Calls
────────────────────────────────────────────────────────────────
0ms     cache miss            cache miss
1ms     acquire sfGroup       wait...
2ms     fetch from API        wait...               1 request
3ms     ...                   wait...
4ms     cache.Set()           wait...
5ms     return data           receive same data
```

Without singleflight, both threads would make separate API calls.

## Kernel Cache Behavior

FUSE uses kernel caching for performance:

**Entry Cache (directory listings):**
- TTL: 30 seconds (default)
- `ls` results cached in kernel
- Invalidated via `EntryNotify()`

**Attribute Cache (file metadata):**
- TTL: 30 seconds (default)
- File size, mtime cached
- Invalidated via `InodeNotify()`

**Page Cache (file contents):**
- Cached until invalidated
- `cat` results cached
- Invalidated via `InodeNotify(ino, 0, -1)`

After writes, LinearFS explicitly invalidates kernel caches to ensure fresh data on next read.

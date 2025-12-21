# Caching Strategy

LinearFS uses a two-tier caching strategy to minimize API calls while ensuring data freshness.

## Cache Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    LinearFS Process                          │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              Internal Caches (20+)                   │    │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐            │    │
│  │  │ teamCache│ │issueCache│ │stateCache│  ...       │    │
│  │  └──────────┘ └──────────┘ └──────────┘            │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
                            │
                            │ InodeNotify / EntryNotify
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    Linux Kernel                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              Kernel FUSE Caches                      │    │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐            │    │
│  │  │Entry     │ │Attribute │ │Page      │            │    │
│  │  │Cache     │ │Cache     │ │Cache     │            │    │
│  │  └──────────┘ └──────────┘ └──────────┘            │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

## Internal Cache Implementation

Location: `internal/cache/cache.go`

### Generic TTL Cache

```go
type Cache[T any] struct {
    entries    map[string]entry[T]
    ttl        time.Duration
    maxEntries int
}

type entry[T] struct {
    value     T
    expiresAt time.Time
}
```

### Features

| Feature | Description |
|---------|-------------|
| Type-safe | Generic `Cache[T]` with compile-time type checking |
| TTL-based | Entries expire after configurable duration |
| Max entries | Evicts oldest-expiring entry when full |
| Prefix delete | `DeleteByPrefix()` for bulk invalidation |
| Thread-safe | Protected by RWMutex |
| Background cleanup | Goroutine removes expired entries |

### API

```go
cache := cache.New[[]api.Issue](60*time.Second, 10000)

cache.Set("key", issues)           // Store with TTL
issues, ok := cache.Get("key")     // Retrieve if not expired
cache.Delete("key")                // Remove single entry
cache.DeleteByPrefix("filtered:")  // Remove all matching
cache.Stop()                       // Stop background cleanup
```

## LinearFS Caches

Defined in `internal/fs/linearfs.go`:

### Fast-Changing Data (60s TTL)

| Cache | Type | Purpose |
|-------|------|---------|
| `teamCache` | `[]Team` | Organization teams |
| `issueCache` | `[]Issue` | All issues per team |
| `issueByIdCache` | `Issue` | Individual issue lookup |
| `filteredIssueCache` | `[]Issue` | Status/priority/label views |
| `myIssueCache` | `[]Issue` | Assigned/created/active |
| `userIssueCache` | `[]Issue` | Per-user issues |
| `commentCache` | `[]Comment` | Issue comments |
| `documentCache` | `[]Document` | Issue/project docs |
| `projectIssueCache` | `[]Issue` | Issues per project |
| `cycleIssueCache` | `[]Issue` | Issues per cycle |

### Slow-Changing Data (600s TTL)

| Cache | Type | Purpose |
|-------|------|---------|
| `stateCache` | `[]State` | Workflow states |
| `labelCache` | `[]Label` | Issue labels |
| `projectCache` | `[]Project` | Team projects |
| `cycleCache` | `[]Cycle` | Team cycles |
| `initiativeCache` | `[]Initiative` | Org initiatives |
| `userCache` | `[]User` | Workspace users |

## Cache Keys

Keys are structured for efficient invalidation:

```
teams                           # All teams
issues:TEAM_ID                  # All issues for team
issue:ISSUE_ID                  # Single issue
filtered:TEAM_ID:status:NAME    # Issues by status
filtered:TEAM_ID:priority:LEVEL # Issues by priority
filtered:TEAM_ID:label:NAME     # Issues by label
filtered:TEAM_ID:assignee:ID    # Issues by assignee
comments:ISSUE_ID               # Comments for issue
documents:ISSUE_ID              # Documents for issue
```

## Invalidation Strategies

### After Issue Edit

```go
func (lfs *LinearFS) InvalidateIssue(teamID, identifier string) {
    // Internal caches
    lfs.issueCache.Delete("issues:" + teamID)
    lfs.issueByIdCache.Delete("issue:" + identifier)
    lfs.filteredIssueCache.DeleteByPrefix("filtered:" + teamID)
    lfs.myIssueCache.Delete("my:assigned")
    lfs.myIssueCache.Delete("my:active")

    // Kernel caches
    lfs.InvalidateKernelInode(issueIno(issueID))
}
```

### After Comment Create

```go
func (lfs *LinearFS) InvalidateComments(issueID string) {
    lfs.commentCache.Delete("comments:" + issueID)
    lfs.InvalidateKernelEntry(commentsNodeIno, "new.md")
}
```

### Prefix-Based Bulk Invalidation

When status changes, all filtered views for that team are stale:

```go
// Invalidate all filtered views for team
lfs.filteredIssueCache.DeleteByPrefix("filtered:" + teamID)

// This removes:
// - filtered:ENG:status:Todo
// - filtered:ENG:status:In Progress
// - filtered:ENG:priority:high
// - filtered:ENG:label:Bug
// - ... all other filters
```

## Kernel Cache Control

### Entry Cache

Caches directory listings (`ls` results):

```go
// Invalidate directory entry
lfs.server.EntryNotify(parentIno, childName)

// Example: After creating comment
lfs.server.EntryNotify(commentsNodeIno, "001-2025-01-15.md")
```

### Inode Cache

Caches file contents and attributes:

```go
// Invalidate file content (full file)
lfs.server.InodeNotify(ino, 0, -1)

// Example: After editing issue
lfs.server.InodeNotify(issueIno(issueID), 0, -1)
```

## Request Deduplication

Prevents thundering herd on cache miss:

```go
type LinearFS struct {
    sfGroup singleflight.Group
}

func (lfs *LinearFS) getTeamIssues(ctx context.Context, teamID string) ([]api.Issue, error) {
    cacheKey := "issues:" + teamID

    result, err, _ := lfs.sfGroup.Do(cacheKey, func() (interface{}, error) {
        // Double-check cache after acquiring singleflight lock
        if issues, ok := lfs.issueCache.Get(cacheKey); ok {
            return issues, nil
        }

        // Only one request actually hits the API
        issues, err := lfs.client.GetTeamIssues(ctx, teamID)
        if err != nil {
            return nil, err
        }

        lfs.issueCache.Set(cacheKey, issues)
        return issues, nil
    })

    return result.([]api.Issue), err
}
```

## Cache Warming

Caches are populated lazily on first access. No proactive warming.

**Trade-offs:**
- Pro: Fast startup, minimal API calls
- Con: First access to each resource is slow

## Configuration

In `~/.config/linearfs/config.yaml`:

```yaml
cache:
  ttl: 60s          # Default TTL for most caches
  max_entries: 10000 # Maximum entries per cache
```

Or via code:

```go
cfg := config.Load()
lfs := fs.NewLinearFS(client, cfg.Cache.TTL, cfg.Cache.MaxEntries)
```

## Debugging

Enable cache debugging:

```bash
LINEARFS_DEBUG_CACHE=1 linearfs mount /mnt/linear
```

Shows:
- Cache hits/misses
- Evictions
- Invalidation events

## Best Practices

1. **Don't rely on instant updates** - Cache TTL means external changes take up to 60s to appear
2. **Writes invalidate immediately** - Changes you make are visible instantly
3. **Use filtered views** - `/by/status/Todo/` is more efficient than grepping all issues
4. **Check states.md/labels.md** - Before setting status/labels to avoid validation errors

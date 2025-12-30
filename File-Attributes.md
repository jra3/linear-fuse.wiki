# File Attributes

LinearFS sets meaningful POSIX file attributes on all files and directories, enabling standard Unix tools to work as expected.

## Ownership

All files and directories are owned by the user who mounted the filesystem:

```bash
$ ls -la /mnt/linear/teams/ENG/issues/ENG-123/
drwxr-xr-x john john issue.md
drwxr-xr-x john john comments/
drwxr-xr-x john john docs/
```

The UID and GID are captured at mount time from the mounting process and applied consistently across all nodes.

### Implementation

Each node type embeds `BaseNode` which provides access to `lfs.uid` and `lfs.gid`:

```go
type BaseNode struct {
    fs.Inode
    lfs *LinearFS
}

func (b *BaseNode) SetOwner(out *fuse.AttrOut) {
    out.Attr.Uid = b.lfs.uid
    out.Attr.Gid = b.lfs.gid
}
```

Ownership is set in two places:
1. **Lookup()** - When a node is first accessed, `out.Attr.Uid/Gid` are set
2. **Getattr()** - For subsequent attribute queries, `SetOwner(out)` is called

## Timestamps

Files have meaningful timestamps from Linear, enabling time-based sorting with `ls -lt`:

```bash
# Sort by modification time (most recently updated first)
$ ls -lt /mnt/linear/my/active/
lrwxrwxrwx john john 26 Dec 10:30 ENG-2680 -> ...
lrwxrwxrwx john john 25 Dec 14:22 ENG-2677 -> ...
lrwxrwxrwx john john 24 Dec 09:15 ENG-2650 -> ...

# Sort by creation time (oldest first)
$ ls -ltr /mnt/linear/teams/ENG/issues/
```

### Timestamp Mapping

| POSIX | Linear Field | Description |
|-------|--------------|-------------|
| **mtime** (modified) | `updatedAt` | Last modification to the issue |
| **ctime** (changed) | `createdAt` | When the issue was created |
| **atime** (accessed) | `updatedAt` | Same as mtime (not separately tracked) |

### Entity-Specific Timestamps

| Entity | mtime | ctime | atime |
|--------|-------|-------|-------|
| Issues | `updatedAt` | `createdAt` | `updatedAt` |
| Issue symlinks | `updatedAt` | `createdAt` | `updatedAt` |
| Projects | `updatedAt` | `createdAt` | `updatedAt` |
| Initiatives | `updatedAt` | `createdAt` | `updatedAt` |
| Cycles | `endsAt` | `startsAt` | `startsAt` |
| Comments | `updatedAt` | `createdAt` | `updatedAt` |
| Documents | `updatedAt` | `createdAt` | `updatedAt` |
| Labels | `now()` | `now()` | `now()` |
| Static files | `now()` | `now()` | `now()` |

### Implementation

Timestamps are set using `SetTimes()` in both Lookup and Getattr:

```go
func (n *IssueNode) Lookup(ctx context.Context, name string, out *fuse.EntryOut) (*fs.Inode, syscall.Errno) {
    // ... create node ...
    out.Attr.SetTimes(&issue.UpdatedAt, &issue.UpdatedAt, &issue.CreatedAt)
    return node, 0
}

func (n *IssueFileNode) Getattr(ctx context.Context, f fs.FileHandle, out *fuse.AttrOut) syscall.Errno {
    // ...
    out.SetTimes(&n.issue.UpdatedAt, &n.issue.UpdatedAt, &n.issue.CreatedAt)
    return 0
}
```

The `SetTimes` signature is: `SetTimes(atime, mtime, ctime *time.Time)`

## Permissions

File permissions indicate what operations are allowed:

| Permission | Meaning | Examples |
|------------|---------|----------|
| `-r--r--r--` (0444) | Read-only | `team.md`, `states.md`, `initiative.md` |
| `-rw-r--r--` (0644) | Editable | `issue.md`, `project.md`, comments, docs |
| `--w-------` (0200) | Write-only trigger | `_create` files |
| `drwxr-xr-x` (0755) | Directory | All directories |
| `lrwxrwxrwx` (0777) | Symlink | Issue symlinks in filtered views |

## Troubleshooting

### Files show `root` as owner

This indicates the node is using `fs.Inode` directly instead of `BaseNode`. Fix by:

1. Change the struct to embed `BaseNode`:
   ```go
   type MyNode struct {
       BaseNode  // not fs.Inode
       // ...
   }
   ```

2. Pass `lfs` when creating the node:
   ```go
   node := &MyNode{BaseNode: BaseNode{lfs: parent.lfs}, ...}
   ```

3. Call `SetOwner(out)` in Getattr:
   ```go
   func (n *MyNode) Getattr(...) syscall.Errno {
       // ...
       n.SetOwner(out)
       return 0
   }
   ```

### Files show epoch timestamp (Dec 31 1969)

This indicates timestamps aren't being set. Ensure both Lookup and Getattr call `SetTimes()`:

```go
// In Lookup
out.Attr.SetTimes(&entity.UpdatedAt, &entity.UpdatedAt, &entity.CreatedAt)

// In Getattr
out.SetTimes(&n.entity.UpdatedAt, &n.entity.UpdatedAt, &n.entity.CreatedAt)
```

Also verify the source data has timestamps populated. For converted types like `CycleIssue` or `ProjectIssue`, ensure the conversion copies timestamp fields:

```go
result[i] = api.CycleIssue{
    ID:         issue.ID,
    Identifier: issue.Identifier,
    CreatedAt:  issue.CreatedAt,  // Don't forget these!
    UpdatedAt:  issue.UpdatedAt,
}
```

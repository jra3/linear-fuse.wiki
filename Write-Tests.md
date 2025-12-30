# Write Tests

This document describes the testing methodology for LinearFS write operations. Write tests verify that filesystem operations correctly modify data both in the Linear API and the local SQLite cache.

## Overview

Write tests validate the full write path:
1. Filesystem operation (mkdir, write file)
2. FUSE handler processes the request
3. Linear API mutation is sent
4. SQLite database is updated
5. Filesystem reflects the change

## Testing Philosophy

### Filesystem-First Verification

Write tests verify changes in order: filesystem first, then SQLite, then API. This approach:

1. **Tests the actual user experience** - Users interact via filesystem, so verify that first
2. **Validates the full stack** - From FUSE handler through SQLite cache to API
3. **Catches cache inconsistencies** - Ensures filesystem and database stay in sync
4. **Confirms API mutations** - Final API check catches bugs where SQLite was updated but API wasn't called

### The Three-Layer Verification

For each write operation, verify in this order:

1. **Filesystem displays correct state** - Re-read the file and check frontmatter
2. **SQLite contains correct state** - Query database directly
3. **API reflects change** - Fetch from Linear API as final confirmation

The first two verifications catch cache/filesystem bugs quickly. The final API verification ensures we actually called the API (not just updated SQLite optimistically). This defense-in-depth approach catches bugs at every layer.

## Writing New Tests

### Test Structure

```go
func TestEditSomeField(t *testing.T) {
    // 1. Skip if write tests disabled
    skipIfNoWriteTests(t)

    // 2. Create test issue via filesystem
    issue, cleanup, err := createTestIssue("Test Name")
    if err != nil {
        t.Fatalf("Failed to create test issue: %v", err)
    }
    defer cleanup()

    // 3. Wait for cache (only after createTestIssue, not after writes)
    waitForCacheExpiry()

    // 4. Read current content via filesystem
    path := issueFilePath(testTeamKey, issue.Identifier)
    content, err := readFileWithRetry(path, defaultWaitTime)
    if err != nil {
        t.Fatalf("Failed to read issue: %v", err)
    }

    // 5. Modify content
    modified, err := modifyFrontmatter(content, "field", newValue)
    if err != nil {
        t.Fatalf("Failed to modify frontmatter: %v", err)
    }

    // 6. Write via filesystem
    if err := os.WriteFile(path, modified, 0644); err != nil {
        t.Fatalf("Failed to write issue: %v", err)
    }

    // 7. Verify via filesystem (no wait needed - writes are synchronous)
    fsIssue, err := getIssueFromFilesystem(issue.Identifier)
    if err != nil {
        t.Fatalf("Failed to get issue from filesystem: %v", err)
    }
    if fsIssue.Field != expectedValue {
        t.Errorf("Expected %q, got %q", expectedValue, fsIssue.Field)
    }

    // 8. Verify SQLite state
    sqliteIssue, err := getIssueFromSQLite(issue.ID)
    if err != nil {
        t.Fatalf("Failed to get issue from SQLite: %v", err)
    }
    if sqliteIssue.Field != expectedValue {
        t.Errorf("SQLite mismatch: expected %q, got %q", expectedValue, sqliteIssue.Field)
    }

    // 9. Final verification: confirm API was actually called
    apiIssue, err := getIssueFromAPI(issue.ID)
    if err != nil {
        t.Fatalf("Failed to get issue from API: %v", err)
    }
    if apiIssue.Field != expectedValue {
        t.Errorf("API mismatch: expected %q, got %q", expectedValue, apiIssue.Field)
    }
}
```

### Available Helpers

#### Test Data Creation

```go
// Creates issue via filesystem mkdir (not API)
issue, cleanup, err := createTestIssue("Title", opts...)

// Options for createTestIssue:
WithDescription("desc")
WithPriority(2)          // 1=urgent, 2=high, 3=medium, 4=low, 0=none
WithDueDate("2025-01-15")
WithEstimate(3)
WithAssigneeID("user-id")
WithStateID("state-id")
WithCycleID("cycle-id")
```

#### Verification Helpers

```go
// Read issue from filesystem and parse frontmatter
fsIssue, err := getIssueFromFilesystem(identifier)
// Returns: *FilesystemIssue with Title, Description, Status, Priority, etc.

// Read issue from SQLite directly
sqliteIssue, err := getIssueFromSQLite(issueID)
// Returns: *api.Issue with all fields

// Read issue from API (use as final verification step)
apiIssue, err := getIssueFromAPI(issueID)
// Returns: *api.Issue fetched directly from Linear API
```

#### Path Builders

```go
issueFilePath(teamKey, identifier)   // .../teams/ENG/issues/ENG-123/issue.md
issueDirPath(teamKey, identifier)    // .../teams/ENG/issues/ENG-123/
issuesPath(teamKey)                  // .../teams/ENG/issues/
commentsPath(teamKey, identifier)    // .../teams/ENG/issues/ENG-123/comments/
docsPath(teamKey, identifier)        // .../teams/ENG/issues/ENG-123/docs/
```

#### Frontmatter Manipulation

```go
// Parse markdown with YAML frontmatter
doc, err := parseFrontmatter(content)
// doc.Frontmatter["field"] - access fields
// doc.Body - description content

// Modify a frontmatter field
modified, err := modifyFrontmatter(content, "field", value)

// Remove a frontmatter field
modified, err := removeFrontmatterField(content, "field")
```

### FilesystemIssue vs api.Issue

The `FilesystemIssue` struct represents how data appears in the filesystem:

```go
type FilesystemIssue struct {
    ID          string    // UUID
    Identifier  string    // "ENG-123"
    Title       string
    Description string    // Body content (not frontmatter)
    Status      string    // State name (e.g., "In Progress")
    Priority    string    // "high", "medium", "low", "urgent", "none"
    Assignee    string    // Email
    DueDate     string    // "2025-01-15"
    Estimate    int
    Cycle       string    // Cycle name
    Project     string    // Project name
    Labels      []string  // Label names
}
```

Note the differences from `api.Issue`:
- `Priority` is a string ("high") not int (2)
- `Status` is a string name, not a State object
- `Labels` is a slice of names, not objects

## Running Write Tests

```bash
# Enable write tests (requires live API)
export LINEAR_API_KEY="lin_api_..."
export LINEARFS_LIVE_API=1
export LINEARFS_WRITE_TESTS=1

# Run all write tests
go test -v ./internal/integration/...

# Run specific test
go test -v -run '^TestEditIssueTitle$' ./internal/integration/...

# Run pattern of tests
go test -v -run '^TestEdit' ./internal/integration/...
```

## Best Practices

### DO

- Create test issues with `[TEST]` prefix via filesystem `mkdir`
- Verify writes through filesystem re-reads first
- Verify SQLite state matches filesystem second
- Verify API state as final confirmation (catches optimistic update bugs)
- Use `skipIfNoWriteTests(t)` at test start
- Use `waitForCacheExpiry()` only after `createTestIssue`, not after writes
- Clean up with `defer cleanup()` even though Linear has no hard delete

### DON'T

- Skip any of the three verification layers
- Use `time.Sleep` for synchronization (writes are synchronous)
- Create issues via API client (use filesystem mkdir)
- Verify API before filesystem/SQLite (order matters for debugging)
- Assume previous test state (each test should be independent)

### Why Three-Layer Verification?

Each layer catches different bugs:

1. **Filesystem** - Catches FUSE handler bugs, marshaling errors, kernel cache issues
2. **SQLite** - Catches upsert bugs, ensures immediate visibility works
3. **API** - Catches optimistic update bugs where SQLite is updated but API wasn't called

API verification is done last because:
- Filesystem/SQLite checks are fast and catch most bugs
- If filesystem and SQLite are wrong, no point checking API
- API check confirms the mutation actually reached Linear

## Test Categories

### Issue Edit Tests
- `TestEditIssueTitle` - Change title
- `TestEditIssueDescription` - Change description body
- `TestEditIssuePriority` - Change priority level
- `TestEditIssueStatus` - Change workflow state
- `TestEditIssueDueDate` - Set due date
- `TestClearIssueDueDate` - Remove due date
- `TestEditIssueEstimate` - Set/change estimate
- `TestEditMultipleFields` - Change multiple fields at once

### Issue Creation Tests
- `TestCreateIssueViaMkdir` - Create issue via mkdir
- `TestCreatedIssueReadable` - New issue immediately readable

### Cycle Tests
- `TestReadIssueCycle` - Read cycle from frontmatter
- `TestSetIssueCycle` - Assign to cycle
- `TestRemoveIssueCycle` - Remove from cycle

## Troubleshooting

### "database is locked" errors
The sync worker may be running concurrent transactions. This is a known issue with high-frequency tests. Consider:
- Increasing test timeouts
- Running fewer tests in parallel
- Checking for SQLite connection leaks

### "created issue not found in filesystem"
The `mkdir` handler may not be upserting to SQLite. Verify:
- `IssuesNode.Mkdir` calls `UpsertIssue` after API creation
- SQLite connection is available in live API mode

### Filesystem shows old data after write
The `Flush` handler may not be updating the in-memory issue or SQLite. Check:
- `IssueFileNode.Flush` updates `i.issue` fields
- `UpsertIssue` is called after API success
- Kernel cache invalidation is working

### Created/deleted items not appearing/disappearing
For create/delete operations that change directory listings:
- **Directory inode must be invalidated** - `InvalidateKernelInode(dirIno)` clears the directory listing cache
- Entry invalidation alone is NOT enough - `InvalidateKernelEntry` only clears individual name lookups
- Delete must update SQLite - Call `store.Queries().DeleteX(ctx, id)` after API delete

Example fix for document creation:
```go
// Wrong: Only invalidates the entry
lfs.InvalidateKernelEntry(docsDirIno(issueID), "_create")

// Correct: Invalidates directory listing AND entries
lfs.InvalidateKernelInode(docsDirIno(issueID))  // Directory readdir cache
lfs.InvalidateKernelEntry(docsDirIno(issueID), "_create")
lfs.InvalidateKernelEntry(docsDirIno(issueID), newDocFilename)
```

### GraphQL fragment missing fields
If created items are not properly linked (e.g., document not appearing under issue):
- Check the GraphQL fragment includes relationship fields (e.g., `issue { id identifier }`)
- The API returns a partial object if fields aren't requested
- SQLite upsert uses returned fields to set foreign keys

## Architecture Reference

```
Test creates issue via mkdir
           ↓
IssuesNode.Mkdir
           ↓
api.Client.CreateIssue (Linear API)
           ↓
UpsertIssue (SQLite) ← Makes it immediately visible
           ↓
Test reads issue.md
           ↓
getIssueFromFilesystem → Verifies filesystem
           ↓
getIssueFromSQLite → Verifies database
           ↓
getIssueFromAPI → Confirms API was called
```

For write operations:
```
Test writes to issue.md
           ↓
IssueFileNode.Write (buffers)
           ↓
IssueFileNode.Flush (on close/sync)
           ↓
api.Client.UpdateIssue (Linear API)
           ↓
Update i.issue in memory
           ↓
UpsertIssue (SQLite) ← Makes change immediately visible
           ↓
Test re-reads issue.md → Verifies filesystem
           ↓
getIssueFromSQLite → Verifies database
           ↓
getIssueFromAPI → Confirms API was called
```

## Relationship to Other Test Types

| Test Type | API Required | Modifies Data | Speed | Purpose |
|-----------|--------------|---------------|-------|---------|
| [Unit Tests](Unit-Tests) | No | No | Fastest | Test individual functions |
| [Fixture Tests](Fixture-Tests) | No | No | Fast | Verify read path |
| Write Tests | Yes | Yes | Slow | Verify write path |

Write tests are the most comprehensive but slowest. They validate the full stack from FUSE handlers through API mutations to SQLite persistence. Run unit tests and fixture tests first to catch regressions quickly, then write tests to confirm API integration works.

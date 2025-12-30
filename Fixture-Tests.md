# Fixture Tests

This document describes the testing methodology for LinearFS fixture-based tests. Fixture tests validate the read path by using pre-populated SQLite data, enabling fast, deterministic tests without requiring a live API connection.

## Overview

Fixture tests validate that the FUSE filesystem correctly displays data from SQLite:

1. SQLite is pre-populated with known test data
2. LinearFS mounts with this data
3. Tests read from the filesystem and verify expected structure/content
4. No API calls are made during test execution

## Testing Philosophy

### Why Fixture Tests?

1. **Fast execution** - No network calls, tests run in milliseconds
2. **Deterministic** - Same data produces same results every time
3. **No API key required** - Anyone can run fixture tests
4. **Isolated** - Tests don't affect real Linear data
5. **CI-friendly** - Can run in any environment

### What Fixture Tests Validate

- **Directory structure** - Teams, issues, projects, cycles exist where expected
- **File contents** - Frontmatter contains required fields, body content is correct
- **Symlinks** - Links resolve to correct targets (by/status, by/label, children, etc.)
- **Filter views** - Issues appear in correct filtered directories
- **File permissions** - _create is write-only, regular files are readable

### What Fixture Tests Do NOT Validate

- API mutations (use [Write Tests](Write-Tests) instead)
- Data freshness or sync behavior
- Rate limiting or network error handling
- Authentication

## Test Data Structure

### Standard Fixtures

The test fixtures provide a consistent dataset:

```
Team: TST (Test Team)
├── Issues: TST-1 through TST-8
│   ├── TST-1: "In Progress", has comments, docs, is parent of TST-2
│   ├── TST-2: Child of TST-1, assigned to user-1
│   ├── TST-3: "Backlog" state
│   ├── TST-4: "In Progress", has Bug label
│   ├── TST-5: "Done" state
│   ├── TST-6: "In Progress", assigned to project
│   ├── TST-7: Unassigned
│   └── TST-8: "In Progress"
├── States: Backlog, Todo, In Progress, Done, Canceled
├── Labels: Bug, Feature, Documentation
├── Users: user-1 (test@example.com), user-2, user-3
├── Project: test-project (contains TST-6)
├── Cycle: Sprint 42
└── Initiative: test-initiative (linked to test-project)
```

### Fixture Builders

Located in `internal/testutil/fixtures/`:

```go
// API type fixtures
FixtureAPITeam()           // Returns api.Team
FixtureAPIStates()         // Returns []api.State
FixtureAPILabels()         // Returns []api.Label
FixtureAPIUsers()          // Returns []api.User
FixtureAPIIssue(opts...)   // Returns api.Issue with options
FixtureAPIIssues(n)        // Returns n sequential issues
FixtureAPIComment()        // Returns api.Comment
FixtureAPIDocument()       // Returns api.Document
FixtureAPIProject()        // Returns api.Project
FixtureAPICycle()          // Returns api.Cycle
FixtureAPIInitiative()     // Returns api.Initiative

// Database population
PopulateTestData(ctx, store)              // Standard dataset
PopulateTeam(ctx, store, team, states, labels, issues)
PopulateComments(ctx, store, issueID, comments)
PopulateDocuments(ctx, store, docs)
PopulateProject(ctx, store, project, teamID)
PopulateCycle(ctx, store, cycle, teamID)
PopulateInitiative(ctx, store, initiative)
```

## Writing Fixture Tests

### Test Structure

```go
func TestFixtureSomething(t *testing.T) {
    // 1. Build path to filesystem location
    path := filepath.Join(teamPath(testTeamKey), "issues", "TST-1")

    // 2. Read from filesystem
    entries, err := os.ReadDir(path)
    if err != nil {
        t.Fatalf("Failed to read directory: %v", err)
    }

    // 3. Verify expected structure/content
    hasExpected := false
    for _, entry := range entries {
        if entry.Name() == "issue.md" {
            hasExpected = true
        }
    }
    if !hasExpected {
        t.Error("Expected issue.md in issue directory")
    }
}
```

### Path Helpers

```go
// Team paths
teamPath(teamKey)                      // .../teams/TST
teamInfoPath(teamKey)                  // .../teams/TST/team.md
teamStatesPath(teamKey)                // .../teams/TST/states.md

// Issue paths
issuesPath(teamKey)                    // .../teams/TST/issues
issueDirPath(teamKey, identifier)      // .../teams/TST/issues/TST-1
issueFilePath(teamKey, identifier)     // .../teams/TST/issues/TST-1/issue.md
commentsPath(teamKey, identifier)      // .../teams/TST/issues/TST-1/comments
commentFilePath(teamKey, id, file)     // .../teams/TST/issues/TST-1/comments/001-....md
newCommentPath(teamKey, identifier)    // .../teams/TST/issues/TST-1/comments/_create
docsPath(teamKey, identifier)          // .../teams/TST/issues/TST-1/docs
docFilePath(teamKey, id, file)         // .../teams/TST/issues/TST-1/docs/Design.md
newDocPath(teamKey, identifier)        // .../teams/TST/issues/TST-1/docs/_create

// Project/cycle paths
projectsPath(teamKey)                  // .../teams/TST/projects
cyclesPath(teamKey)                    // .../teams/TST/cycles

// Label paths
labelsPath(teamKey)                    // .../teams/TST/labels
labelFilePath(teamKey, filename)       // .../teams/TST/labels/Bug.md

// Filter view paths
byPath(teamKey)                        // .../teams/TST/by
byStatusPath(teamKey, status)          // .../teams/TST/by/status/In Progress
byAssigneePath(teamKey)                // .../teams/TST/by/assignee
byLabelPath(teamKey)                   // .../teams/TST/by/label
searchPath(teamKey)                    // .../teams/TST/search

// User paths
usersPath()                            // .../users
userPath(username)                     // .../users/john-doe

// My paths
myPath()                               // .../my
myAssignedPath()                       // .../my/assigned
myCreatedPath()                        // .../my/created
myActivePath()                         // .../my/active

// Initiative paths
initiativesPath()                      // .../initiatives
initiativePath(slug)                   // .../initiatives/test-initiative
```

### Parsing Helpers

```go
// Parse markdown with YAML frontmatter
doc, err := parseFrontmatter(content)
// doc.Frontmatter["field"] - access fields
// doc.Body - content after frontmatter
```

## Test Categories

### Directory Structure Tests

Verify directories exist and contain expected entries:

```go
func TestFixtureIssueDirectoryContents(t *testing.T) {
    entries, err := os.ReadDir(issueDirPath(testTeamKey, "TST-1"))
    // Verify: issue.md, comments/, docs/, children/ exist
}

func TestFixtureCommentsDirectoryListing(t *testing.T) {
    entries, err := os.ReadDir(commentsPath(testTeamKey, "TST-1"))
    // Verify: _create + expected comment files
}
```

### File Content Tests

Verify files contain correct frontmatter and body:

```go
func TestFixtureIssueFileContainsRequiredFields(t *testing.T) {
    content, err := os.ReadFile(issueFilePath(testTeamKey, "TST-1"))
    doc, err := parseFrontmatter(content)

    requiredFields := []string{"id", "identifier", "title", "status", "priority"}
    for _, field := range requiredFields {
        if _, ok := doc.Frontmatter[field]; !ok {
            t.Errorf("Missing required field %q", field)
        }
    }
}
```

### Symlink Tests

Verify symlinks point to correct targets and resolve:

```go
func TestFixtureChildSymlinkTarget(t *testing.T) {
    childLink := filepath.Join(issueDirPath(testTeamKey, "TST-1"), "children", "TST-2")
    target, err := os.Readlink(childLink)

    if target != "../TST-2" {
        t.Errorf("Expected ../TST-2, got %s", target)
    }
}

func TestFixtureSymlinkResolvable(t *testing.T) {
    linkPath := filepath.Join(myAssignedPath(), "TST-2")
    info, err := os.Stat(linkPath)  // Stat follows symlinks

    if !info.IsDir() {
        t.Error("Symlink should resolve to a directory")
    }
}
```

### Filter View Tests

Verify issues appear in correct filtered directories:

```go
func TestFixtureByStatusContainsIssues(t *testing.T) {
    inProgressPath := filepath.Join(teamPath(testTeamKey), "by", "status", "In Progress")
    entries, err := os.ReadDir(inProgressPath)

    // TST-1, TST-4, TST-6, TST-8 should be here
    expected := map[string]bool{"TST-1": false, "TST-4": false, "TST-6": false}
    for _, entry := range entries {
        expected[entry.Name()] = true
    }

    for id, found := range expected {
        if !found {
            t.Errorf("Expected %s in In Progress", id)
        }
    }
}

func TestFixtureByLabelContainsIssues(t *testing.T) {
    bugPath := filepath.Join(teamPath(testTeamKey), "by", "label", "Bug")
    // TST-4 has Bug label
}

func TestFixtureUnassignedContainsIssues(t *testing.T) {
    unassignedPath := filepath.Join(teamPath(testTeamKey), "by", "assignee", "unassigned")
    // TST-7 is unassigned
}
```

### Permission Tests

Verify file permissions are correct:

```go
func TestFixtureNewMdWriteOnly(t *testing.T) {
    _, err := os.ReadFile(newCommentPath(testTeamKey, "TST-1"))
    if err == nil {
        t.Error("_create should be write-only and not readable")
    }
}
```

## Running Fixture Tests

```bash
# Run all fixture tests (default mode - no API key needed)
go test -v ./internal/integration/...

# Run specific fixture test
go test -v -run '^TestFixture' ./internal/integration/...

# Run with race detection
go test -race -v ./internal/integration/...
```

## Best Practices

### DO

- Name fixture tests with `TestFixture` prefix for easy filtering
- Use path helpers instead of hardcoding paths
- Test both existence and content where appropriate
- Verify symlinks both exist and resolve correctly
- Check for required frontmatter fields
- Use `t.Skip()` when fixtures might not have expected data

### DON'T

- Make API calls in fixture tests (use write tests for that)
- Modify filesystem state (fixture tests are read-only)
- Depend on test execution order
- Hardcode fixture values that might change
- Skip testing edge cases (unassigned, empty collections, etc.)

## Adding New Fixtures

When adding new entity types or relationships:

1. **Add fixture builders** in `internal/testutil/fixtures/api.go`:
```go
func FixtureAPINewEntity() api.NewEntity {
    return api.NewEntity{
        ID:   "entity-1",
        Name: "Test Entity",
        // ...
    }
}
```

2. **Add population helper** in `internal/testutil/fixtures/fstest.go`:
```go
func PopulateNewEntity(ctx context.Context, store *db.Store, entity api.NewEntity) error {
    params, err := db.APINewEntityToDBNewEntity(entity)
    if err != nil {
        return err
    }
    return store.Queries().UpsertNewEntity(ctx, params)
}
```

3. **Update `testdata_test.go`** to include new entity in standard test setup

4. **Write fixture tests** in `fixture_*_test.go`:
```go
func TestFixtureNewEntityDirectoryExists(t *testing.T) {
    // Test the new entity appears in filesystem
}
```

## Fixture Test File Organization

```
internal/integration/
├── fixture_read_test.go       # Core read tests (issues, comments, docs)
├── fixture_extended_test.go   # Extended tests (cycles, initiatives, filters)
├── testdata_test.go           # Test setup and helpers
├── helpers_test.go            # Path builders and utilities
└── integration_test.go        # Test main and shared setup
```

## Relationship to Other Test Types

| Test Type | API Required | Modifies Data | Speed | Purpose |
|-----------|--------------|---------------|-------|---------|
| [Unit Tests](Unit-Tests) | No | No | Fastest | Test individual functions |
| Fixture Tests | No | No | Fast | Verify read path |
| [Write Tests](Write-Tests) | Yes | Yes | Slow | Verify write path |

Unit tests form the foundation, testing packages in isolation. Fixture tests build on top, verifying the FUSE filesystem correctly displays data. Write tests complete the picture by testing mutations against the live API.

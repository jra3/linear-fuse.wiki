# Unit Tests

This document describes the testing methodology for LinearFS unit tests. Unit tests validate individual packages in isolation without requiring a mounted filesystem or live API connection.

## Overview

Unit tests validate that individual functions and packages work correctly:

1. No FUSE filesystem mounting required
2. No Linear API connection required
3. Tests run in complete isolation
4. Use mocks, temp files, or in-memory data structures

## Testing Philosophy

### Why Unit Tests?

1. **Fastest execution** - No I/O overhead, tests run in microseconds
2. **Complete isolation** - No external dependencies
3. **Easy debugging** - Single function under test
4. **CI-friendly** - Run anywhere without configuration
5. **Refactoring safety** - Catch regressions immediately

### What Unit Tests Validate

- **Pure functions** - Input → output transformations
- **Data conversion** - API ↔ DB ↔ Markdown conversions
- **Cache behavior** - TTL, eviction, thread safety
- **Query logic** - Repository method behavior
- **Sync logic** - Pagination, error handling, retries

### What Unit Tests Do NOT Validate

- FUSE filesystem behavior (use [Fixture Tests](Fixture-Tests))
- API mutations (use [Write Tests](Write-Tests))
- End-to-end workflows
- Kernel interactions

## Test Patterns

### Table-Driven Tests

The preferred pattern for testing functions with multiple input/output cases:

```go
func TestParse(t *testing.T) {
    tests := []struct {
        name            string
        content         string
        wantFrontmatter map[string]any
        wantBody        string
        wantErr         bool
    }{
        {
            name:            "empty content",
            content:         "",
            wantFrontmatter: map[string]any{},
            wantBody:        "",
        },
        {
            name:    "valid frontmatter with body",
            content: "---\ntitle: My Title\n---\nBody content.",
            wantFrontmatter: map[string]any{
                "title": "My Title",
            },
            wantBody: "Body content.",
        },
        {
            name:    "unclosed frontmatter",
            content: "---\ntitle: Test\nNo closing delimiter",
            wantErr: true,
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            doc, err := Parse([]byte(tt.content))

            if tt.wantErr {
                if err == nil {
                    t.Errorf("Parse() expected error, got nil")
                }
                return
            }

            if err != nil {
                t.Errorf("Parse() unexpected error: %v", err)
                return
            }

            // Verify results...
        })
    }
}
```

### Test Helper Functions

Use `t.Helper()` for reusable setup code:

```go
func setupTestDB(t *testing.T) (*db.Store, func()) {
    t.Helper()
    dbPath := filepath.Join(t.TempDir(), "test.db")
    store, err := db.Open(dbPath)
    if err != nil {
        t.Fatalf("Failed to open test database: %v", err)
    }
    return store, func() { store.Close() }
}

func TestSQLiteRepository_Teams(t *testing.T) {
    store, cleanup := setupTestDB(t)
    defer cleanup()

    repo := NewSQLiteRepository(store, nil)
    // ... test logic
}
```

### Dependency Injection for Parallelization

Tests that read environment variables or other global state can't safely run in parallel. Refactor to inject dependencies:

```go
// Before: Reads global environment directly - NOT parallel-safe
func Load() (*Config, error) {
    cfg := DefaultConfig()
    if apiKey := os.Getenv("LINEAR_API_KEY"); apiKey != "" {
        cfg.APIKey = apiKey
    }
    return cfg, nil
}

// After: Accepts env lookup function - parallel-safe
func Load() (*Config, error) {
    return LoadWithEnv(os.Getenv)
}

func LoadWithEnv(getenv func(string) string) (*Config, error) {
    cfg := DefaultConfig()
    if apiKey := getenv("LINEAR_API_KEY"); apiKey != "" {
        cfg.APIKey = apiKey
    }
    return cfg, nil
}
```

Tests can then use isolated mock environments:

```go
// mockEnv creates an environment lookup function from a map
func mockEnv(env map[string]string) func(string) string {
    return func(key string) string {
        return env[key]
    }
}

func TestLoadEnvOverridesFile(t *testing.T) {
    t.Parallel()  // Now safe!

    env := mockEnv(map[string]string{
        "XDG_CONFIG_HOME": t.TempDir(),
        "LINEAR_API_KEY":  "test_key",
    })

    cfg, err := LoadWithEnv(env)
    // ...
}
```

### Mock Implementations

Create mock types that implement interfaces for testing:

```go
// mockAPIClient implements APIClient for testing
type mockAPIClient struct {
    teams          []api.Team
    issuesByTeam   map[string][]api.Issue
    getTeamsCalls  int32
    simulateError  error
}

func newMockAPIClient() *mockAPIClient {
    return &mockAPIClient{
        teams:        []api.Team{},
        issuesByTeam: make(map[string][]api.Issue),
    }
}

func (m *mockAPIClient) GetTeams(ctx context.Context) ([]api.Team, error) {
    atomic.AddInt32(&m.getTeamsCalls, 1)
    if m.simulateError != nil {
        return nil, m.simulateError
    }
    return m.teams, nil
}
```

### Roundtrip Tests

Test bidirectional conversions to ensure data integrity:

```go
func TestParseRenderRoundtrip(t *testing.T) {
    original := "---\ntitle: Test\nstatus: Done\n---\nBody content"

    // Parse
    doc, err := Parse([]byte(original))
    if err != nil {
        t.Fatalf("Parse() error: %v", err)
    }

    // Render
    rendered, err := Render(doc)
    if err != nil {
        t.Fatalf("Render() error: %v", err)
    }

    // Parse again
    doc2, err := Parse(rendered)
    if err != nil {
        t.Fatalf("Parse() after render error: %v", err)
    }

    // Verify data preserved
    if doc.Body != doc2.Body {
        t.Errorf("Roundtrip body changed: %q -> %q", doc.Body, doc2.Body)
    }
}
```

### Temp Directories

Use `t.TempDir()` for tests that need file system access:

```go
func TestOpenAndClose(t *testing.T) {
    dbPath := filepath.Join(t.TempDir(), "test.db")

    store, err := Open(dbPath)
    if err != nil {
        t.Fatalf("Open failed: %v", err)
    }
    defer store.Close()

    // Verify file exists
    if _, err := os.Stat(dbPath); os.IsNotExist(err) {
        t.Error("Database file was not created")
    }
}
```

## Package-Specific Guidelines

### marshal package

Tests for markdown ↔ API type conversion:

```go
func TestIssueToMarkdown(t *testing.T) {
    issue := &api.Issue{
        ID:         "issue-123",
        Identifier: "ENG-456",
        Title:      "Fix bug",
        Priority:   2,
    }

    content, err := IssueToMarkdown(issue)
    if err != nil {
        t.Fatalf("IssueToMarkdown() error: %v", err)
    }

    // Verify expected content
    if !strings.Contains(string(content), "identifier: ENG-456") {
        t.Error("Missing identifier in output")
    }
}
```

### db package

Tests for SQLite operations using temp databases:

```go
func TestUpsertAndGetIssue(t *testing.T) {
    store := openTestStore(t)
    defer store.Close()
    ctx := context.Background()

    issue := api.Issue{
        ID:         "issue-123",
        Identifier: "TST-1",
        Title:      "Test Issue",
    }

    params, _ := db.APIIssueToDBIssue(issue)
    err := store.Queries().UpsertIssue(ctx, params)
    if err != nil {
        t.Fatalf("UpsertIssue failed: %v", err)
    }

    got, err := store.Queries().GetIssue(ctx, "issue-123")
    if err != nil {
        t.Fatalf("GetIssue failed: %v", err)
    }
    if got.Title != "Test Issue" {
        t.Errorf("Title = %q, want %q", got.Title, "Test Issue")
    }
}
```

### repo package

Tests for repository methods with mock or real SQLite:

```go
func TestSQLiteRepository_Issues(t *testing.T) {
    store, cleanup := setupTestDB(t)
    defer cleanup()

    repo := NewSQLiteRepository(store, nil)
    ctx := context.Background()

    // Seed data
    // ...

    // Test repository method
    issues, err := repo.GetTeamIssues(ctx, "team-1")
    if err != nil {
        t.Fatalf("GetTeamIssues failed: %v", err)
    }
    if len(issues) != expectedCount {
        t.Errorf("Got %d issues, want %d", len(issues), expectedCount)
    }
}
```

### cache package

Tests for TTL cache behavior:

```go
func TestExpiration(t *testing.T) {
    c := New[string](50 * time.Millisecond, 0)

    c.Set("key", "value")

    // Should exist immediately
    if _, ok := c.Get("key"); !ok {
        t.Error("Key should exist before expiration")
    }

    // Wait for expiration
    time.Sleep(60 * time.Millisecond)

    // Should be expired
    if _, ok := c.Get("key"); ok {
        t.Error("Key should be expired")
    }
}
```

### config package

Tests for configuration loading use dependency injection to enable parallel execution:

```go
func TestLoadWithConfigFile(t *testing.T) {
    t.Parallel()

    tmpDir := t.TempDir()
    configDir := filepath.Join(tmpDir, "linearfs")
    os.MkdirAll(configDir, 0755)

    configPath := filepath.Join(configDir, "config.yaml")
    os.WriteFile(configPath, []byte(`api_key: "test_key"`), 0644)

    env := mockEnv(map[string]string{
        "XDG_CONFIG_HOME": tmpDir,
    })

    cfg, err := LoadWithEnv(env)
    if err != nil {
        t.Fatalf("LoadWithEnv() error: %v", err)
    }
    if cfg.APIKey != "test_key" {
        t.Errorf("APIKey = %q, want %q", cfg.APIKey, "test_key")
    }
}
```

### sync package

Tests for sync worker with mock API client:

```go
func TestWorker_SyncsTeams(t *testing.T) {
    store, cleanup := setupTestDB(t)
    defer cleanup()

    mock := newMockAPIClient()
    mock.teams = []api.Team{
        {ID: "team-1", Key: "ENG", Name: "Engineering"},
    }

    worker := NewWorker(store, mock, WorkerConfig{
        SyncInterval: time.Hour, // Won't trigger during test
    })

    ctx := context.Background()
    err := worker.syncOnce(ctx)
    if err != nil {
        t.Fatalf("syncOnce failed: %v", err)
    }

    // Verify team was synced to database
    teams, _ := store.Queries().GetTeams(ctx)
    if len(teams) != 1 {
        t.Errorf("Expected 1 team, got %d", len(teams))
    }
}
```

### api package

Tests for API client, types, and stats tracking:

```go
// stats_test.go - Per-operation call tracking
func TestAPIStats_Record(t *testing.T) {
    stats := NewAPIStats()
    defer stats.Close()

    stats.Record("GetTeams", 100*time.Millisecond, nil)
    stats.Record("GetTeams", 150*time.Millisecond, nil)
    stats.Record("UpdateIssue", 200*time.Millisecond, errors.New("failed"))

    // Verify counts and error tracking
    if stats.operations["GetTeams"].Count != 2 {
        t.Error("Expected 2 GetTeams calls")
    }
    if stats.operations["UpdateIssue"].Errors != 1 {
        t.Error("Expected 1 error for UpdateIssue")
    }
}

func TestExtractOpName(t *testing.T) {
    tests := []struct {
        query string
        want  string
    }{
        {"query GetTeams { teams { nodes { id } } }", "GetTeams"},
        {"mutation UpdateIssue($id: String!) { ... }", "UpdateIssue"},
        {"{ teams { nodes { id } } }", "unknown"},  // No operation name
    }
    // ...
}
```

### fs package

Tests for FUSE node behavior without mounting:

```go
// cycles_test.go - Cycle name formatting
func TestCycleName(t *testing.T) {
    tests := []struct {
        cycle api.Cycle
        want  string
    }{
        {
            cycle: api.Cycle{Number: 1, Name: ""},
            want:  "Cycle 1",
        },
        {
            cycle: api.Cycle{Number: 42, Name: "Sprint 42"},
            want:  "Sprint 42",
        },
    }
    // ...
}

// search_test.go - Query encoding/decoding
func TestDecodeSearchQuery(t *testing.T) {
    tests := []struct {
        encoded string
        want    string
    }{
        {"hello+world", "hello world"},
        {"login%20bug", "login bug"},
    }
    // ...
}

// invalidation_test.go - Cache invalidation (no-op methods)
func TestInvalidateTeamIssues(t *testing.T) {
    lfs := &LinearFS{}
    lfs.InvalidateTeamIssues("team-123")  // Should not panic
}
```

The fs package has extensive unit tests covering:
- `cycles_test.go` - Cycle name generation
- `users_test.go` - User display name formatting
- `search_test.go` - Query encoding, symlink targets
- `filter_test.go` - Priority level mapping
- `comments_test.go` - Comment filename generation
- `documents_test.go` - Document slug handling
- `projects_test.go` - Project node behavior
- `initiatives_test.go` - Initiative node behavior
- `invalidation_test.go` - Cache invalidation methods
- `labels_test.go` - Label file node behavior

## Running Unit Tests

```bash
# Run all unit tests
make test

# Run specific package
go test -v ./internal/marshal/...

# Run with race detection
go test -race ./...

# Run specific test
go test -v -run '^TestParse$' ./internal/marshal/...
```

## Coverage

```bash
# Quick coverage summary per package
make test-cover

# Full coverage report (unit + integration tests merged)
make coverage

# Open HTML coverage report in browser
make coverage-html
```

### Why Integration Tests Need Special Handling

By default, `go test -cover` only measures coverage of the package being tested. For integration tests, this shows `[no statements]` because the integration package only contains test files.

Integration tests exercise code in other packages (fs, repo, db, etc.) via FUSE. Since the FUSE server runs **in-process** (same Go process as tests), we can measure this coverage using `-coverpkg`:

```bash
# Default: only measures integration package (useless)
go test ./internal/integration/... -cover
# coverage: [no statements]

# With -coverpkg: measures packages being exercised (useful!)
go test ./internal/integration/... -cover \
  -coverpkg=./internal/fs/...,./internal/repo/...,./internal/db/...
# coverage: 30.0% of statements
```

The `make coverage` target handles this automatically by:
1. Running unit tests with coverage
2. Running integration tests with `-coverpkg` for cross-package coverage
3. Merging the coverage profiles into a single report

## Best Practices

### DO

- Use table-driven tests for multiple input cases
- Use `t.Helper()` in setup functions
- Use `t.TempDir()` for file-based tests (auto-cleaned)
- Use `t.Run()` for subtests with descriptive names
- Test error cases, not just happy paths
- Test edge cases (empty input, nil pointers, zero values)
- Use `t.Parallel()` for independent tests
- Keep tests focused on one behavior

### DON'T

- Use `time.Sleep()` for synchronization (use channels or conditions)
- Share state between tests
- Depend on test execution order
- Skip error case testing
- Write overly complex test setup
- Test implementation details (test behavior, not structure)

## Test File Organization

```
internal/
├── api/
│   ├── client.go
│   ├── client_test.go      # API client tests
│   ├── types.go
│   └── types_test.go       # Type helper tests
├── cache/
│   ├── cache.go
│   └── cache_test.go       # TTL cache tests
├── config/
│   ├── config.go
│   └── config_test.go      # Config loading tests (uses mockEnv)
├── db/
│   ├── store.go
│   └── store_test.go       # SQLite tests
├── marshal/
│   ├── frontmatter.go
│   ├── frontmatter_test.go # Parse/Render tests
│   ├── issue.go
│   ├── issue_test.go       # Issue conversion tests
│   ├── document.go
│   └── document_test.go    # Document conversion tests
├── repo/
│   ├── sqlite.go
│   ├── sqlite_test.go      # SQLite repo tests
│   ├── mock.go
│   └── mock_test.go        # Mock repo tests
└── sync/
    ├── worker.go
    └── worker_test.go      # Sync worker tests
```

## Relationship to Other Test Types

| Test Type | Speed | Isolation | Dependencies | Purpose |
|-----------|-------|-----------|--------------|---------|
| Unit Tests | Fastest | Complete | None | Test individual functions |
| [Fixture Tests](Fixture-Tests) | Fast | High | FUSE mount, SQLite | Test read path |
| [Write Tests](Write-Tests) | Slow | Low | FUSE mount, Linear API | Test write path |

Unit tests form the foundation of the test pyramid - they're the fastest to run and should cover the most code paths. Fixture and write tests build on top to validate integration behavior.

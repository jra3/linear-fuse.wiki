# SQLite Internals

Low-level details about SQLite usage in LinearFS.

## Time Format Handling

**Critical**: SQLite and Linear's GraphQL API use different time formats that are incompatible with Go's `time.Parse()`.

### The Problem

| Source | Format | Example |
|--------|--------|---------|
| Linear API (GraphQL) | RFC3339 | `2025-12-23T21:35:36.017Z` |
| SQLite | Space-separated | `2025-12-23 21:35:36.017+00:00` |

The difference is subtle but critical: RFC3339 uses `T` as a separator, SQLite uses a space.

The SQLite driver is configured with `_time_format=sqlite` in `db/store.go`:

```go
connStr := "file:" + escapedPath + "?_time_format=sqlite"
```

This causes SQLite to return timestamps as space-separated strings. When code uses `time.Parse(time.RFC3339, s)` on these strings, it **fails silently** and returns a zero time.

### The Bug This Caused

The sync worker's incremental sync relies on `last_issue_updated_at` stored in `sync_meta`. This value was being parsed with RFC3339, which failed, resulting in:

1. `last_issue_updated_at` always being zero
2. Every sync treating ALL issues as "updated"
3. 1297 issues re-synced every 2 minutes instead of incremental sync
4. Massive API rate limit consumption

### The Solution

Use the `parseTime()` helper functions that try multiple formats:

**In `internal/repo/sqlite.go`:**
```go
var sqliteTimeFormats = []string{
    time.RFC3339,
    time.RFC3339Nano,
    "2006-01-02 15:04:05.999999999-07:00", // SQLite with timezone
    "2006-01-02 15:04:05.999999999Z07:00",
    "2006-01-02 15:04:05-07:00",
    "2006-01-02 15:04:05Z07:00",
    "2006-01-02 15:04:05",                 // SQLite without timezone
}

func parseTime(v interface{}) time.Time {
    if v == nil {
        return time.Time{}
    }
    switch t := v.(type) {
    case time.Time:
        return t
    case string:
        for _, layout := range sqliteTimeFormats {
            if parsed, err := time.Parse(layout, t); err == nil {
                return parsed
            }
        }
        return time.Time{}
    default:
        return time.Time{}
    }
}
```

**In `internal/sync/worker.go`:**
```go
func parseSQLiteTime(s string) time.Time {
    for _, layout := range sqliteTimeFormats {
        if t, err := time.Parse(layout, s); err == nil {
            return t
        }
    }
    return time.Time{}
}
```

### When to Use These Helpers

Always use `parseTime()` or `parseSQLiteTime()` when:

1. Parsing results from `MAX()`, `MIN()`, or other aggregate functions (return `interface{}`)
2. Parsing optional/nullable time columns
3. Parsing any time value from a raw SQLite query

sqlc-generated code handles most time conversions automatically via `sql.NullTime`, but aggregate queries and raw SQL need manual parsing.

### Alternative Approaches

Instead of parsing multiple formats, you could:

1. **Change driver config**: Use `_time_format=rfc3339` instead of `_time_format=sqlite`
   - Pros: Consistent RFC3339 everywhere
   - Cons: May break existing databases, need migration

2. **Store times as Unix timestamps**: Use `INTEGER` columns with epoch seconds
   - Pros: Unambiguous, fast comparisons
   - Cons: Less readable in raw SQL, need conversion layer

3. **Use ISO8601 with T separator**: Custom serialization
   - Pros: Standard format
   - Cons: More code, still need parsing

The multi-format parser approach was chosen to be backwards-compatible and handle both API and SQLite sources.

## Connection String Parameters

The SQLite connection uses these parameters:

```go
connStr := "file:" + path + "?_time_format=sqlite"
```

| Parameter | Value | Purpose |
|-----------|-------|---------|
| `_time_format` | `sqlite` | Use SQLite's native time format |
| `_journal_mode` | (default: delete) | Could use WAL for better concurrency |
| `_foreign_keys` | (default: off) | Enable with `_foreign_keys=on` |

## WAL Mode

SQLite uses Write-Ahead Logging (WAL) mode by default on modern systems. This creates two additional files:

```
cache.db       # Main database
cache.db-shm   # Shared memory file
cache.db-wal   # Write-ahead log
```

**Important**: When deleting/moving the database, remove all three files together.

## Query Performance Tips

1. **Indexed columns**: Always add indexes for columns used in WHERE clauses
2. **Covering indexes**: Include frequently-selected columns in compound indexes
3. **EXPLAIN QUERY PLAN**: Use to verify index usage
4. **Avoid `SELECT *`**: sqlc generates specific column lists automatically

Example query analysis:
```sql
EXPLAIN QUERY PLAN
SELECT * FROM issues WHERE team_id = ? AND state_name = ?;
```

## Common Gotchas

1. **Time parsing**: Use `parseTime()`, never `time.Parse(time.RFC3339, s)` directly
2. **NULL handling**: Use `sql.NullString`, `sql.NullInt64`, etc. for nullable columns
3. **Transaction scope**: Keep transactions short to avoid lock contention
4. **JSON columns**: Store with `json.Marshal`, retrieve with `json.Unmarshal`
5. **File locking**: Only one process can write at a time (use sync worker)

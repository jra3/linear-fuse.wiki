# API Statistics Tracking

LinearFS includes built-in instrumentation to track GraphQL API calls, helping monitor usage patterns and avoid Linear's rate limits.

## Background

Linear allows **1,500 requests per hour**. LinearFS implements:
- Token bucket rate limiting (2 req/sec, burst of 50)
- Per-operation call tracking with latency metrics
- Rolling hourly window for rate limit monitoring

## Enabling Stats Logging

Stats are always collected (low overhead), but logging is opt-in:

```bash
LINEARFS_API_STATS=1 linearfs mount /mnt/linear
```

When enabled, stats are logged every 5 minutes to stderr:

```
[API-STATS] 5min: 67 calls | 234/hr (15.6% of limit) | rate-wait: 1.2s
  GetTeamIssuesPage           45  avg:180ms
  GetIssueComments            12  avg:95ms
  UpdateIssue                  7  avg:220ms  errors:1
  CreateComment                3  avg:150ms
```

On graceful shutdown (Ctrl+C), final stats are printed:

```
[API-STATS] Final stats:
[API-STATS] 5min: 12 calls | 456/hr (30.4% of limit) | rate-wait: 3.5s
  GetTeamIssuesPage          180  avg:175ms
  GetTeamStates               24  avg:85ms
  ...
```

## Metrics Tracked

### Per-Operation Metrics

| Metric | Description |
|--------|-------------|
| Count | Total calls since startup |
| Avg Latency | Average response time (request only, excludes rate limit wait) |
| Errors | Failed calls (network errors, API errors, GraphQL errors) |

### Global Metrics

| Metric | Description |
|--------|-------------|
| 5min calls | Calls in the last 5 minutes |
| Hourly count | Calls in the last hour (rolling window) |
| % of limit | Percentage of Linear's 1,500/hr limit used |
| rate-wait | Cumulative time spent waiting for rate limiter |

## Implementation Details

### Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        API Client                            │
│                                                              │
│  ┌──────────────────┐     ┌──────────────────────────────┐  │
│  │     query()      │────▶│         APIStats             │  │
│  │                  │     │                              │  │
│  │ - Extract opName │     │ - operations map (per-op)   │  │
│  │ - Time request   │     │ - recentCalls (rolling 1hr) │  │
│  │ - Record stats   │     │ - rateLimitWaitNs (atomic)  │  │
│  └──────────────────┘     └──────────────────────────────┘  │
│                                   │                          │
│                                   ▼                          │
│                           ┌──────────────┐                   │
│                           │ Periodic Log │ (every 5min)     │
│                           │  goroutine   │                   │
│                           └──────────────┘                   │
└─────────────────────────────────────────────────────────────┘
```

### Key Files

| File | Purpose |
|------|---------|
| `internal/api/stats.go` | APIStats struct, recording, formatting, periodic logger |
| `internal/api/stats_test.go` | Unit tests for stats functionality |
| `internal/api/client.go` | Integration point - records every query() call |

### Thread Safety

- `operations` map protected by `sync.RWMutex`
- `rateLimitWaitNs` uses `atomic.AddInt64`
- Rolling window cleanup happens during `Record()` calls

### Rolling Window

The `recentCalls` slice stores timestamps of all API calls. Old entries (>1 hour) are cleaned up during each `Record()` call, keeping memory bounded.

## Interpreting the Output

### Healthy Usage Pattern

```
[API-STATS] 5min: 45 calls | 180/hr (12.0% of limit)
  GetTeamIssuesPage           30  avg:150ms
  GetTeamStates                8  avg:75ms
  GetTeamLabels                7  avg:80ms
```

- Low percentage of hourly limit
- No rate-wait time (not hitting rate limiter)
- No errors

### Heavy Usage Pattern

```
[API-STATS] 5min: 120 calls | 890/hr (59.3% of limit) | rate-wait: 45.2s
  GetTeamIssuesPage          450  avg:180ms
  SearchIssues               280  avg:220ms
  GetIssueComments           160  avg:95ms
```

- High percentage of limit - may need to reduce sync frequency
- Significant rate-wait time - requests are being throttled
- Consider if search or comments are being over-fetched

### Error Pattern

```
[API-STATS] 5min: 30 calls | 150/hr (10.0% of limit)
  GetTeamIssuesPage           25  avg:180ms  errors:3
  UpdateIssue                  5  avg:250ms  errors:1
```

- Errors indicate API failures or network issues
- Check Linear status or network connectivity

## Debug Environment Variables

| Variable | Purpose |
|----------|---------|
| `LINEARFS_API_STATS=1` | Enable periodic stats logging |
| `LINEARFS_DEBUG_API=1` | Log every API call with operation name and variables |
| `LINEARFS_DEBUG_RATE=1` | Log rate limiter wait times |

All three can be combined:

```bash
LINEARFS_API_STATS=1 LINEARFS_DEBUG_API=1 LINEARFS_DEBUG_RATE=1 linearfs mount /mnt/linear
```

## Graceful Shutdown

The stats logger runs as a background goroutine. On shutdown:

1. `LinearFS.Close()` is called
2. Calls `Client.Close()`
3. Calls `APIStats.Close()`
4. Stops ticker, logs final stats, waits for goroutine to exit

This ensures no goroutine leaks and final stats are always printed.

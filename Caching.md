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

---

## Cache Inventory

LinearFS maintains 20 separate caches:

| Cache | Type | TTL | Key Format | Description |
|-------|------|-----|------------|-------------|
| `teamCache` | `[]Team` | 60s | `"teams"` | All teams |
| `issueCache` | `[]Issue` | 60s | `"issues:{teamID}"` | All issues for a team (master cache) |
| `issueByIdCache` | `Issue` | 60s | `"{identifier}"` (e.g., `"ENG-123"`) | Individual issues by identifier |
| `filteredIssueCache` | `[]Issue` | 60s | `"{filter}:{teamID}:{value}"` | Filtered issue views |
| `stateCache` | `[]State` | 600s | `"states:{teamID}"` | Workflow states (10x TTL) |
| `labelCache` | `[]Label` | 600s | `"labels:{teamID}"` | Team + workspace labels (10x TTL) |
| `cycleCache` | `[]Cycle` | 60s | `"cycles:{teamID}"` | Team cycles/sprints |
| `cycleIssueCache` | `[]CycleIssue` | 60s | `"cycle-issues:{cycleID}"` | Issues in a cycle |
| `projectCache` | `[]Project` | 60s | `"projects:{teamID}"` | Team projects |
| `projectIssueCache` | `[]ProjectIssue` | 60s | `"project-issues:{projectID}"` | Issues in a project |
| `myIssueCache` | `[]Issue` | 60s | `"my"` | Viewer's assigned issues |
| `myCreatedCache` | `[]Issue` | 60s | `"created"` | Viewer's created issues |
| `myActiveCache` | `[]Issue` | 60s | `"active"` | Viewer's active (non-closed) issues |
| `userCache` | `[]User` | 600s | `"users"` or `"members:{teamID}"` | Users/team members (10x TTL) |
| `userIssueCache` | `[]Issue` | 60s | `"user-issues:{userID}"` | Issues assigned to a user |
| `commentCache` | `[]Comment` | 60s | `"comments:{issueID}"` | Comments on an issue |
| `documentCache` | `[]Document` | 60s | `"docs:{scope}:{id}"` | Documents (issue/project/team) |
| `initiativeCache` | `[]Initiative` | 60s | `"initiatives"` | All initiatives |
| `milestoneCache` | `[]Milestone` | 60s | `"milestones:{projectID}"` | Project milestones |
| `projectUpdateCache` | `[]ProjectUpdate` | 60s | `"project-updates:{projectID}"` | Project status updates |
| `initiativeUpdateCache` | `[]InitiativeUpdate` | 60s | `"initiative-updates:{initiativeID}"` | Initiative status updates |

### Filtered Issue Cache Keys

| Filter Type | Key Format | Example |
|-------------|------------|---------|
| By status | `"status:{teamID}:{statusName}"` | `"status:abc123:Todo"` |
| By priority | `"priority:{teamID}:{level}"` | `"priority:abc123:2"` |
| By label | `"label:{teamID}:{labelName}"` | `"label:abc123:Bug"` |
| By assignee | `"assignee:{teamID}:{userID}"` | `"assignee:abc123:user456"` |
| Unassigned | `"unassigned:{teamID}"` | `"unassigned:abc123"` |

---

## Cold Cache Fetch Characteristics

When cache is empty (cold start or after TTL expiry):

### Team Issues (`issueCache`)

```
Access: ls /teams/ENG/issues/
API Calls: ceil(total_issues / 100) - paginated
Example: 500 issues = 5 API calls
         10,000 issues = 100 API calls
Latency: 2-5 seconds (small), 25-30 seconds (10k+ issues)
```

**Side effect:** Also populates `issueByIdCache` for each fetched issue via `cacheIssuesByIdentifier()`.

### Filtered Issues (`filteredIssueCache`)

```
Access: ls /teams/ENG/by/status/Todo/
```

| Scenario | API Calls | Latency |
|----------|-----------|---------|
| Master cache populated | 0 (client-side filter) | <1ms |
| Master cache empty | ceil(matching_issues / 100) | 1-3s |

### Individual Issue (`issueByIdCache`)

```
Access: cat /teams/ENG/issues/ENG-123/issue.md
```

| Scenario | API Calls |
|----------|-----------|
| In `issueByIdCache` | 0 |
| Not cached, but in `issueCache` | 0 (extracted) |
| Completely cold | 1 |

### Comments, Documents, Labels

```
Access: ls .../comments/ or .../docs/ or .../labels/
API Calls: 1 per resource type
```

---

## In-Place Cache Updates

These operations update the cache directly after successful API mutations:

### Issue Update - `IssueFileNode.Flush()`

```go
// API returns the updated issue
updatedIssue, err := client.UpdateIssue(ctx, issueID, updates)

// In-place update (NOT invalidation)
lfs.UpdateCachedIssue(updatedIssue)  // issueByIdCache[identifier] = updatedIssue
i.issue = *updatedIssue               // Local node state
```

**Result:** Next read sees updated data without API call.

### Comment Create - `NewCommentNode.Flush()`

```go
comment, err := client.CreateComment(ctx, issueID, body)

// Append to existing cache if populated
if comments, ok := commentCache.Get(key); ok {
    commentCache.Set(key, append(comments, *comment))
} else {
    lfs.InvalidateIssueComments(issueID)  // Force refetch
}
```

### Document Create - `NewDocumentNode.Flush()`

```go
doc, err := client.CreateDocument(ctx, input)

// Append to existing cache by scope
if docs, ok := documentCache.Get(key); ok {
    documentCache.Set(key, append(docs, *doc))
} else {
    lfs.InvalidateIssueDocuments(issueID)  // Force refetch
}
```

### Label Create - `NewLabelNode.Flush()`

```go
label, err := client.CreateLabel(ctx, teamID, input)

if labels, ok := labelCache.Get(key); ok {
    labelCache.Set(key, append(labels, *label))
} else {
    lfs.InvalidateTeamLabels(teamID)
}
```

### Project/Initiative Update Create

```go
update, err := client.CreateProjectUpdate(ctx, projectID, body, health)

if updates, ok := projectUpdateCache.Get(key); ok {
    projectUpdateCache.Set(key, append(updates, *update))
} else {
    lfs.InvalidateProjectUpdates(projectID)
}
```

---

## Cache Invalidation Triggers

### Issue Update - `IssueFileNode.Flush()`

**Smart invalidation based on changed fields:**

| Field Changed | Caches Invalidated |
|---------------|-------------------|
| `title`, `description` | None (in-place update only) |
| `stateId` (status) | `filteredIssueCache` status keys, `myActiveCache` |
| `priority` | `filteredIssueCache` priority keys |
| `labelIds` / `removedLabelIds` | `filteredIssueCache` label keys |
| `assigneeId` | `filteredIssueCache` assignee + unassigned keys, `userIssueCache` (old & new), `myIssueCache` |
| `projectId` | `projectIssueCache` (old & new) |
| `cycleId` | `cycleIssueCache` (old cycle) |

**Always invalidated:**
- `issueCache` (team issue list)
- Kernel inode cache for the issue file

**Preserved (NOT invalidated):**
- `issueByIdCache` (updated in-place)
- Unrelated filter types

### Issue Create - `IssuesNode.Mkdir()`

```
Invalidated:
├── issueCache["issues:{teamID}"]
├── myIssueCache["my"]
├── myCreatedCache["created"]
├── myActiveCache["active"]
├── filteredIssueCache (ALL filters for team)  ← NUCLEAR
└── Kernel entry cache
```

### Issue Archive - `IssuesNode.Rmdir()`

```
Invalidated:
├── issueCache (via ArchiveIssue)
├── myIssueCache (via ArchiveIssue)
├── userIssueCache (if assigned)
├── issueByIdCache[identifier]
├── filteredIssueCache (ALL filters)  ← NUCLEAR
├── projectIssueCache (if in project)
└── Kernel entry cache
```

### Comment Operations

| Operation | Cache Action |
|-----------|--------------|
| Create | In-place append OR `InvalidateIssueComments()` |
| Update | `InvalidateIssueComments()` |
| Delete | `InvalidateIssueComments()` |

### Document Operations

| Operation | Cache Action |
|-----------|--------------|
| Create | In-place append OR invalidate by scope |
| Update | Invalidate by scope (issue/team/project) |
| Delete | Invalidate by scope |

### Label Operations

| Operation | Cache Action |
|-----------|--------------|
| Create | In-place append OR `InvalidateTeamLabels()` |
| Update | `InvalidateTeamLabels()` |
| Delete | `InvalidateTeamLabels()` |

### Project Operations

| Operation | Cache Action |
|-----------|--------------|
| Create | `InvalidateTeamProjects()` |
| Update | `InvalidateTeamProjects()`, `initiativeCache` |
| Archive | `InvalidateTeamProjects()` |

---

## Problematic Behaviors

### 1. Nuclear Invalidation on Issue Create/Archive

**Problem:** Creating or archiving a single issue invalidates ALL filtered caches.

```go
// In IssuesNode.Mkdir and Rmdir
n.lfs.InvalidateFilteredIssues(n.team.ID)  // Clears ALL filters
```

**Impact:** After creating one issue, browsing any filter view requires fresh API calls.

**Severity:** High for large teams with many filter views.

### 2. No In-Place Update for Master Issue List

**Problem:** `issueCache` is always invalidated, never updated in-place.

```go
// Always invalidates
lfs.InvalidateTeamIssues(teamID)
```

**Impact:** After any issue edit, the entire team issue list is refetched on next access.

**Severity:** High for teams with 1000+ issues.

### 3. Filtered Cache Staleness After Master Refresh

**Problem:** Client-side filtered results don't track their source.

```
Time 0: issueCache populated, filteredIssueCache["status:team:Todo"] derived
Time 30s: issueCache TTL expires, refetched with updates
Time 45s: filteredIssueCache["status:team:Todo"] still has old data (TTL not expired)
```

**Impact:** Filtered views may show stale data for up to TTL seconds after master is refreshed.

**Severity:** Medium - causes temporary inconsistency.

### 4. Append-Only Works If Cache Exists

**Problem:** In-place append only works if cache was previously accessed.

```go
if comments, ok := commentCache.Get(key); ok {
    commentCache.Set(key, append(comments, *comment))
} else {
    // Cache was never populated - new comment not cached
    lfs.InvalidateIssueComments(issueID)
}
```

**Impact:** Creating a comment when comments weren't previously listed doesn't populate cache.

**Severity:** Low - just means first subsequent access fetches from API.

### 5. Cross-Cache Inconsistency Window

**Problem:** Same issue exists in multiple caches with potentially different states.

```
After updating ENG-123 status from "Todo" to "Done":

issueByIdCache["ENG-123"]           → Issue{status: "Done"}  ✓ Updated
issueCache["issues:team1"]          → Invalidated, will refetch
filteredIssueCache["status:...:Todo"] → Invalidated  ✓
filteredIssueCache["label:...:Bug"]   → Still contains old ENG-123 data  ✗
```

**Impact:** Label filter might show issue with old status until TTL expires.

**Severity:** Medium - data is stale but not incorrect for the filter criteria.

### 6. TTL-Based Expiry Without Refresh

**Problem:** Hot caches expire at fixed TTL regardless of access frequency.

**Impact:** Frequently accessed data expires and must be refetched.

**Severity:** Medium - causes periodic latency spikes.

### 7. Cold Start Performance

**Problem:** No cache persistence across restarts.

```
Restart → All caches empty → First access to each resource hits API
```

**Impact:** Poor UX after restart, especially for large workspaces.

**Severity:** High for large teams.

---

## Kernel Cache Layer

FUSE maintains kernel-level caches (TTL: 30s default):

| Cache Type | Caches | Invalidation Method |
|------------|--------|---------------------|
| Entry cache | Directory listings | `server.EntryNotify(parentIno, name)` |
| Attribute cache | File metadata (size, mtime) | `server.InodeNotify(ino, 0, 0)` |
| Page cache | File contents | `server.InodeNotify(ino, 0, -1)` |

After writes, LinearFS explicitly invalidates kernel caches.

---

## Cache Flow Diagrams

### Read Flow

```
cat /teams/ENG/issues/ENG-123/issue.md
     │
     ▼
issueByIdCache.Get("ENG-123")
     │
     ├─ HIT → Return cached issue → Generate markdown
     │
     └─ MISS
          │
          ▼
     issueCache.Get("issues:teamID")
          │
          ├─ HIT → Find issue in list → Cache in issueByIdCache → Return
          │
          └─ MISS
               │
               ▼
          API: GetIssue(id)
               │
               ▼
          Cache in issueByIdCache → Return
```

### Write Flow (Issue Update)

```
echo "..." > /teams/ENG/issues/ENG-123/issue.md
     │
     ▼
IssueFileNode.Write() → Buffer content
     │
     ▼
IssueFileNode.Flush()
     │
     ├─ Parse markdown, detect changes
     │
     ▼
API: UpdateIssue(id, updates) → Returns updated issue
     │
     ├─ IN-PLACE: issueByIdCache.Set("ENG-123", updatedIssue)
     │
     ├─ INVALIDATE based on changed fields:
     │   ├─ status changed? → filteredIssueCache.DeleteByPrefix("status:team:")
     │   ├─ priority changed? → filteredIssueCache.DeleteByPrefix("priority:team:")
     │   ├─ labels changed? → filteredIssueCache.DeleteByPrefix("label:team:")
     │   └─ assignee changed? → filteredIssueCache.DeleteByPrefix("assignee:team:")
     │                          userIssueCache.Delete(oldAssignee)
     │                          userIssueCache.Delete(newAssignee)
     │
     ├─ ALWAYS: issueCache.Delete("issues:teamID")
     │
     └─ KERNEL: InodeNotify(issueIno)
```

### Filtered View Flow

```
ls /teams/ENG/by/status/Todo/
     │
     ▼
filteredIssueCache.Get("status:team:Todo")
     │
     ├─ HIT → Return cached list
     │
     └─ MISS
          │
          ▼
     issueCache.Get("issues:teamID")  (master cache)
          │
          ├─ HIT → Client-side filter → Cache result → Return
          │
          └─ MISS → API: GetTeamIssuesByStatus() → Cache result → Return
```

---

## Configuration

```yaml
# ~/.config/linearfs/config.yaml
cache:
  ttl: 60s           # Default TTL (states/labels/users use 10x)
  max_entries: 10000 # Per-cache limit
```

---

## Summary: What Happens on Each Operation

| Operation | In-Place Update | Caches Invalidated |
|-----------|-----------------|-------------------|
| Read issue | - | - |
| Edit issue (title only) | `issueByIdCache` | `issueCache` |
| Edit issue (status) | `issueByIdCache` | `issueCache`, status filters, `myActiveCache` |
| Edit issue (assignee) | `issueByIdCache` | `issueCache`, assignee filters, `userIssueCache` (2), `myIssueCache` |
| Create issue | - | `issueCache`, `myIssueCache`, `myCreatedCache`, ALL filters |
| Archive issue | - | `issueCache`, `myIssueCache`, `issueByIdCache`, `userIssueCache`, ALL filters |
| Create comment | Append if cached | `commentCache` (if not cached) |
| Update comment | - | `commentCache` |
| Delete comment | - | `commentCache` |
| Create document | Append if cached | `documentCache` (if not cached) |
| Create label | Append if cached | `labelCache` (if not cached) |
| Update project | - | `projectCache`, `initiativeCache` |

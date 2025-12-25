# Attachments

LinearFS supports two types of attachments on issues:

1. **Embedded files** - Images and files uploaded to Linear (shown in `attachments/`)
2. **External links** - GitHub PRs, Slack threads, Figma links, etc. (shown in `issue.md` frontmatter)

## Embedded Files

Files embedded in issue descriptions or comments appear in the `attachments/` directory:

```
/teams/ENG/issues/ENG-123/
├── issue.md
├── comments/
├── docs/
└── attachments/
    ├── screenshot.png
    ├── design-spec.pdf
    └── error-log.txt
```

### Viewing Attachments

```bash
# List attachments
ls /teams/ENG/issues/ENG-123/attachments/

# Check file sizes (accurate after sync)
ls -l /teams/ENG/issues/ENG-123/attachments/

# Open an image
open /teams/ENG/issues/ENG-123/attachments/screenshot.png

# Copy to local disk
cp /teams/ENG/issues/ENG-123/attachments/design-spec.pdf ~/Desktop/
```

### Lazy Fetching

Attachment files are **not** downloaded during sync. Instead:

1. **Sync**: Metadata (URL, filename, size) is extracted and stored in SQLite
2. **First read**: File content is fetched from Linear's CDN
3. **Subsequent reads**: Content served from memory cache

This keeps sync fast while still providing access to large files.

### Filename Extraction

Filenames come from the markdown syntax in the issue:

```markdown
![screenshot.png](https://uploads.linear.app/.../abc123.png)
```

- The display name (`screenshot.png`) becomes the filename
- If no display name, the URL path is used
- UUID prefixes are stripped: `abc123-screenshot.png` → `screenshot.png`

### Duplicate Handling

If multiple files have the same name, suffixes are added:

```
image.png
image (2).png
image (3).png
```

### Limitations

- **Read-only**: Cannot upload files via filesystem
- **No persistent cache**: Files re-downloaded after restart
- **Session-scoped cache**: Large files may consume memory

## External Links

External attachments from integrations appear in the `links:` frontmatter of `issue.md`:

```yaml
---
id: abc123
identifier: ENG-123
title: "Fix authentication bug"
links:
  - type: github-pr
    title: "feat: Fix auth flow"
    url: https://github.com/org/repo/pull/456
  - type: slack
    title: "Discussion thread"
    url: https://slack.com/archives/C123/p456
  - type: figma
    title: "Login redesign mockups"
    url: https://figma.com/file/...
---
```

### Link Types

Common `type` values from Linear integrations:

| Type | Source |
|------|--------|
| `github-pr` | GitHub Pull Request |
| `github-issue` | GitHub Issue |
| `gitlab-mr` | GitLab Merge Request |
| `slack` | Slack message/thread |
| `figma` | Figma design file |
| `notion` | Notion page |
| `sentry` | Sentry issue |
| `zendesk` | Zendesk ticket |
| `url` | Generic URL |

### Link Properties

Each link has:

- `type` - Integration source
- `title` - Display title
- `url` - Full URL to external resource
- `subtitle` - Optional additional context (sometimes present)

### Usage

Links are read-only in the filesystem. To add/remove links, use the Linear web app or API.

```bash
# View links in issue frontmatter
cat /teams/ENG/issues/ENG-123/issue.md | head -30
```

## Database Schema

### embedded_files table

```sql
CREATE TABLE embedded_files (
    id TEXT PRIMARY KEY,
    issue_id TEXT NOT NULL,
    url TEXT NOT NULL UNIQUE,
    filename TEXT NOT NULL,
    mime_type TEXT,
    file_size INTEGER,
    source TEXT NOT NULL,     -- "description" or "comment:{id}"
    synced_at DATETIME NOT NULL
);
```

### attachments table

```sql
CREATE TABLE attachments (
    id TEXT PRIMARY KEY,
    issue_id TEXT NOT NULL,
    title TEXT NOT NULL,
    url TEXT NOT NULL,
    source_type TEXT,         -- "github-pr", "slack", etc.
    synced_at DATETIME NOT NULL,
    data JSON NOT NULL
);
```

## Sync Behavior

During background sync:

1. **Issue descriptions** are scanned for Linear CDN URLs
2. **Comments** are scanned for Linear CDN URLs
3. **Attachments API** is queried for external links
4. HTTP HEAD requests fetch file sizes without downloading content
5. All metadata stored in SQLite

The sync worker extracts URLs using this pattern:
```
https://uploads.linear.app/[^\s\)\]"']+
```

## Implementation

Key files:

- `internal/fs/attachments.go` - FUSE nodes for attachments directory
- `internal/sync/worker.go` - URL extraction and metadata sync
- `internal/api/types.go` - Attachment and EmbeddedFile types
- `internal/db/schema.sql` - Database tables

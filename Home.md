# LinearFS Wiki

LinearFS is a FUSE filesystem that exposes Linear.app as editable markdown files. Uses SQLite for persistent caching with background sync.

## Documentation

- [[Architecture]] - System design, components, and directory structure
- [[Data Flow]] - How reads and writes work through the system
- [[Caching]] - SQLite cache, sync worker, and kernel caches
- [[File Attributes]] - Ownership, timestamps, and permissions
- [[Attachments]] - Embedded files and external link attachments

### Database

- [[SQLite Internals]] - Time format handling, connection params, common gotchas

### Operations

- [[API Stats]] - Monitoring API usage and rate limits

### Testing

- [[Unit Tests]] - Testing individual packages in isolation
- [[Fixture Tests]] - Testing the read path with SQLite fixtures
- [[Write Tests]] - Testing mutations with live API

## Quick Start

```bash
# Set API key
export LINEAR_API_KEY="lin_api_xxxxx"

# Mount
linearfs mount ~/mnt/linear

# Browse issues
ls ~/mnt/linear/teams/ENG/issues/

# Edit an issue
vim ~/mnt/linear/teams/ENG/issues/ENG-123/issue.md

# Check validation errors after failed write
cat ~/mnt/linear/teams/ENG/issues/ENG-123/.error
```

## Links

- [README](https://github.com/jra3/linear-fuse#readme) - Installation and setup
- [Issues](https://github.com/jra3/linear-fuse/issues) - Bug reports and feature requests

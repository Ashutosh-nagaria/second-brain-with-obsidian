# Second Brain

Personal knowledge management vault.

## Structure

| Folder | Owner | Purpose |
|--------|-------|---------|
| `raw/` | You | Source documents, never modified |
| `wiki/` | Claude | Synthesized knowledge pages |
| `journal/` | You | Daily notes |
| `content/` | Mixed | Content pipeline drafts |

## Rules

- `raw/` is append-only and read-only for Claude. Drop files in; nothing gets changed or deleted.
- `wiki/` is Claude's domain. Pages are created and maintained automatically from raw sources.
- Everything in `wiki/log.md` is append-only — it is the audit trail of what Claude has processed.

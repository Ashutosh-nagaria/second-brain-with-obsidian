# raw/

Your source documents. This folder is **never modified by Claude** — files here are inputs only.

Drop exports, notes, and articles into the appropriate subfolder. Claude reads from here and writes synthesized output to `wiki/`.

## Subfolders

| Folder | Contents |
|--------|----------|
| `claude-exports/` | Conversation exports from Claude |
| `chatgpt-exports/` | Conversation exports from ChatGPT |
| `notion-exports/` | Pages and databases exported from Notion |
| `granola-exports/` | Meeting notes exported from Granola |
| `articles/` | Saved articles, PDFs, clippings |
| `notes/` | Freeform personal notes, voice memos, quick captures |

## Conventions

- File names should be descriptive; dates in `YYYY-MM-DD` prefix are helpful for time-sensitive material.
- Do not reorganize files once added — the log in `wiki/log.md` references them by path.

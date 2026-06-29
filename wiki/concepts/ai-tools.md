---
title: AI Tools
category: concepts
tags: [tools, claude, vfs]
sources: [raw/src/lib/tools/str-replace.ts, raw/src/lib/tools/file-manager.ts]
updated: 2026-06-29
---

# AI Tools

Claude interacts with the VFS through two tools registered in [[modules/chat-api]].

## str_replace_editor

File content editor modeled after a text editor. Built by `buildStrReplaceTool(fileSystem)`.

| Command | Args | Effect |
|---------|------|--------|
| `view` | `path`, optional `view_range` | List directory or show file with line numbers |
| `create` | `path`, `file_text` | Create file with parent dirs |
| `str_replace` | `path`, `old_str`, `new_str` | Replace all occurrences |
| `insert` | `path`, `insert_line`, `new_str` | Insert line at index |
| `undo_edit` | — | Not supported (returns error) |

Parameters validated with Zod (`TextEditorParameters`).

## file_manager

Structural operations via `buildFileManagerTool(fileSystem)` (Vercel AI SDK `tool()`).

| Command | Args | Effect |
|---------|------|--------|
| `rename` | `path`, `new_path` | Rename/move file or directory |
| `delete` | `path` | Delete file or directory tree |

Returns `{ success, message | error }` objects.

## Client mirror

Server tools mutate a request-scoped VFS. The client **must** apply the same tool calls via `FileSystemContext.handleToolCall` so the UI and preview stay in sync. See [[flows/tool-call-handling]].

## Related

- [[modules/virtual-file-system]]
- [[flows/component-generation]]

## Source references

- `raw/src/lib/tools/str-replace.ts`
- `raw/src/lib/tools/file-manager.ts`
- `raw/src/lib/contexts/file-system-context.tsx`

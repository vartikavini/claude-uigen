---
title: Tool Call Handling Flow
category: flows
tags: [tools, vfs, sync]
sources: [raw/src/lib/contexts/file-system-context.tsx, raw/src/lib/contexts/chat-context.tsx]
updated: 2026-06-29
---

# Tool Call Handling Flow

How streamed AI tool calls become VFS mutations and preview refreshes on the client.

## Sequence

```mermaid
sequenceDiagram
  participant API as /api/chat
  participant Stream as AI SDK stream
  participant Chat as ChatProvider
  participant FS as FileSystemContext
  participant Preview as PreviewFrame

  API->>Stream: tool-call chunk
  Stream->>Chat: onToolCall
  Chat->>FS: handleToolCall(toolCall)
  FS->>FS: mutate VirtualFileSystem
  FS->>FS: refreshTrigger++
  FS->>Preview: useEffect dependency
  Preview->>Preview: rebuild iframe
```

## handleToolCall dispatch

### str_replace_editor

| command | Client action |
|---------|---------------|
| `create` | `createFileWithParents` → `createFile` |
| `str_replace` | `replaceInFile` → `updateFile` |
| `insert` | `insertInFile` → `updateFile` |

Note: `view` runs server-side only (Claude reads result in stream); client does not handle `view`.

### file_manager

| command | Client action |
|---------|---------------|
| `rename` | `renameFile` (updates `selectedFile` if needed) |
| `delete` | `deleteFile` |

## Server/client duplication

The API reconstructs VFS from the request body and runs the same tool `execute` functions so Claude's multi-step reasoning sees up-to-date file contents **within one HTTP request**. The client's VFS is updated independently from streamed tool-call events so the UI reflects changes without waiting for `onFinish`.

## Error handling

Tool methods return strings like `Error: File not found`. Client checks `result.startsWith("Error:")` and skips refresh mutations on failure.

## Related

- [[concepts/ai-tools]]
- [[concepts/virtual-fs]]
- [[modules/chat-api]]

## Source references

- `raw/src/lib/contexts/file-system-context.tsx`
- `raw/src/lib/contexts/chat-context.tsx`

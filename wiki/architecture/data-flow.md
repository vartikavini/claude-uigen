---
title: Data Flow
category: architecture
tags: [architecture, chat, vfs, preview, persistence]
sources: [raw/src/app/api/chat/route.ts, raw/CLAUDE.md]
updated: 2026-06-29
---

# Data Flow

End-to-end path from user message to live preview and optional persistence.

## High-level diagram

```mermaid
sequenceDiagram
  participant User
  participant Chat as ChatInterface
  participant Ctx as ChatContext
  participant API as /api/chat
  participant Claude
  participant VFS as VirtualFileSystem
  participant Preview as PreviewFrame

  User->>Chat: message
  Chat->>Ctx: handleSubmit
  Ctx->>API: messages + serialized VFS + projectId
  API->>Claude: streamText + tools
  Claude-->>API: tool calls (streamed)
  API-->>Ctx: data stream
  Ctx->>VFS: handleToolCall
  VFS->>Preview: refreshTrigger++
  Preview->>Preview: Babel transpile + iframe srcdoc
  API->>API: onFinish → Prisma (if auth + projectId)
```

## Layers

| Layer | Location | Responsibility |
|-------|----------|----------------|
| UI | `raw/src/components/` | Chat, editor, preview panels |
| Client state | `raw/src/lib/contexts/` | VFS instance, chat hook, tool sync |
| API | `raw/src/app/api/chat/route.ts` | Streaming, tools, save on finish |
| AI | `raw/src/lib/provider.ts` | Claude or mock model |
| Transform | `raw/src/lib/transform/jsx-transformer.ts` | Babel + import map + HTML |
| Persistence | Prisma + sessionStorage | Auth projects vs anon work |

## Request payload

Each chat POST includes:

- `messages` — conversation history (system prompt added server-side)
- `files` — `Record<string, FileNode>` from `fileSystem.serialize()`
- `projectId` — optional; triggers save when user is authenticated

## Tool execution split

Tools run **twice** in effect:

1. **Server** — `buildStrReplaceTool` / `buildFileManagerTool` mutate a reconstructed VFS so Claude sees consistent state within a multi-step turn.
2. **Client** — `onToolCall` in [[modules/chat-api]] applies the same mutations to the browser VFS and bumps `refreshTrigger`.

See [[flows/tool-call-handling]] for the client path.

## Persistence hooks

- **During chat:** anonymous users → `sessionStorage` via [[concepts/anon-vs-authenticated]]
- **After stream:** authenticated + `projectId` → `Project.messages` and `Project.data` in `onFinish`

## Related

- [[flows/component-generation]]
- [[concepts/virtual-fs]]
- [[concepts/preview-pipeline]]
- [[modules/chat-api]]

## Source references

- `raw/src/app/api/chat/route.ts`
- `raw/src/lib/contexts/chat-context.tsx`
- `raw/src/lib/contexts/file-system-context.tsx`
- `raw/CLAUDE.md`

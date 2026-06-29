---
title: Component Generation Flow
category: flows
tags: [generation, chat, preview]
sources: [raw/src/app/api/chat/route.ts, raw/src/lib/contexts/chat-context.tsx]
updated: 2026-06-29
---

# Component Generation Flow

Step-by-step path from user prompt to rendered React component.

## Steps

1. **User submits message** — `MessageInput` → `handleSubmit` in `ChatProvider`
2. **Request assembled** — Current messages + `fileSystem.serialize()` + optional `projectId`
3. **API receives POST** — System prompt prepended; VFS reconstructed server-side
4. **Claude streams** — Text deltas and tool calls over data stream
5. **Tool calls applied (client)** — `onToolCall` → `handleToolCall` → VFS mutations → `refreshTrigger++`
6. **Preview updates** — `PreviewFrame` transpiles all files, sets iframe `srcdoc`
7. **Stream completes** — If authenticated, `onFinish` persists to Prisma
8. **Anon tracking** — If no project, `setHasAnonWork` writes sessionStorage

## Multi-step tool loops

Claude may call tools repeatedly in one turn (`maxSteps: 40`). Each step:

- Server executes tool against its VFS copy
- Client receives tool result in stream and mirrors mutation
- Preview refreshes after each client-side application

## Mock provider path

Without API key, `MockLanguageModel` emits a fixed 4-step sequence: create component → enhance → create `App.jsx` → summary. Limited to `maxSteps: 4`.

## User iteration

Subsequent messages include full chat history and current VFS state, so Claude can refine existing files via `str_replace` rather than recreating from scratch.

## Related

- [[architecture/data-flow]]
- [[concepts/ai-tools]]
- [[components/preview-frame]]

## Source references

- `raw/src/lib/contexts/chat-context.tsx`
- `raw/src/app/api/chat/route.ts`
- `raw/src/lib/prompts/generation.tsx`

---
title: Chat API
category: modules
tags: [api, streaming, ai, tools]
sources: [raw/src/app/api/chat/route.ts]
updated: 2026-06-29
---

# Chat API

`POST /api/chat` is the central orchestration point: it prepends the generation system prompt, reconstructs the virtual file system, streams Claude responses with tool access, and optionally persists project state.

## Responsibilities

- Accept `messages`, serialized `files`, and optional `projectId`
- Inject `generationPrompt` as an ephemeral-cached system message
- Rebuild `VirtualFileSystem` from client-serialized nodes
- Call `streamText` with `str_replace_editor` and `file_manager` tools
- Return a Vercel AI SDK data stream response
- On finish, save messages + VFS to Prisma when authenticated

## Key configuration

| Setting | Value | Notes |
|---------|-------|-------|
| Model | `claude-haiku-4-5` via `getLanguageModel()` | Mock when no API key |
| `maxTokens` | 10,000 | |
| `maxSteps` | 40 (real) / 4 (mock) | Prevents mock loop repetition |
| `maxDuration` | 120s | Route export |

## System prompt

Prepended from `raw/src/lib/prompts/generation.tsx`:

- Require root `/App.jsx` with default export
- Use Tailwind CSS, `@/` import alias
- No HTML entry files

## Persistence (`onFinish`)

When `projectId` is set:

1. Verify session via `getSession()`
2. Merge messages with `appendResponseMessages`
3. `prisma.project.update` with `messages` (JSON string) and `data` (serialized VFS)

Unauthenticated requests with `projectId` log an error and skip save.

## Client integration

[[components/chat-interface]] → `ChatProvider` uses `@ai-sdk/react` `useChat`:

```typescript
useAIChat({
  api: "/api/chat",
  body: { files: fileSystem.serialize(), projectId },
  onToolCall: ({ toolCall }) => handleToolCall(toolCall),
});
```

## Related

- [[concepts/ai-tools]]
- [[flows/tool-call-handling]]
- [[flows/project-persistence]]
- [[modules/virtual-file-system]]

## Source references

- `raw/src/app/api/chat/route.ts`
- `raw/src/lib/prompts/generation.tsx`
- `raw/src/lib/provider.ts`
- `raw/src/lib/tools/str-replace.ts`
- `raw/src/lib/tools/file-manager.ts`

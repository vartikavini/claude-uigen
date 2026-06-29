---
title: Virtual File System (Concept)
category: concepts
tags: [vfs, state, client]
sources: [raw/src/lib/file-system.ts, raw/src/lib/contexts/file-system-context.tsx]
updated: 2026-06-29
---

# Virtual File System (Concept)

The VFS is the runtime model for all AI-generated code. It exists only in memory (browser) and in JSON blobs (API/DB), never on the host filesystem.

## Why virtual?

- Instant preview without build step or disk I/O
- Safe sandbox: generated code cannot touch the Next.js app files
- Easy serialize/sync between client, server tools, and Prisma

## Central loop

1. Claude mutates VFS via [[concepts/ai-tools]]
2. Client `handleToolCall` mirrors mutations
3. `refreshTrigger` increments
4. [[components/preview-frame]] reads `getAllFiles()` and rebuilds iframe

## Entry point rule

Every generated project **must** expose `/App.jsx` (default export). The generation prompt enforces this; preview falls back to other paths if missing.

## Import alias

AI code uses `@/` for local imports (e.g. `@/components/Button`). [[modules/jsx-transformer]] maps these to Blob URLs.

## State ownership

| Context | Role |
|---------|------|
| Browser `FileSystemProvider` | Authoritative UI state |
| Server VFS in `/api/chat` | Reconstructed per request for tool execution |
| Prisma `Project.data` | Durable snapshot for authenticated users |
| `sessionStorage` | Anonymous work buffer |

## Related

- [[modules/virtual-file-system]]
- [[flows/tool-call-handling]]
- [[architecture/data-flow]]

## Source references

- `raw/src/lib/file-system.ts`
- `raw/src/lib/contexts/file-system-context.tsx`

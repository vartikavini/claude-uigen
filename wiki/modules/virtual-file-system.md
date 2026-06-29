---
title: Virtual File System Module
category: modules
tags: [vfs, file-system, serialization]
sources: [raw/src/lib/file-system.ts]
updated: 2026-06-29
---

# Virtual File System Module

`VirtualFileSystem` in `raw/src/lib/file-system.ts` is an in-memory tree of files and directories. Nothing is written to disk during AI generation; the VFS is the single source of truth for generated code until export or persistence.

## Responsibilities

- CRUD on files and directories under a virtual root `/`
- Path normalization (leading slash, no trailing slash except root)
- Auto-create parent directories on file creation
- Serialize/deserialize for API transport and Prisma storage
- Text-editor commands used by AI tools (`view`, `create`, `str_replace`, `insert`)

## Key types

```typescript
interface FileNode {
  type: "file" | "directory";
  name: string;
  path: string;
  content?: string;
  children?: Map<string, FileNode>;
}
```

## Core APIs

| Method | Purpose |
|--------|---------|
| `createFile` / `createDirectory` | Add nodes; parents created as needed |
| `readFile` / `updateFile` / `deleteFile` | File I/O |
| `rename` | Move/rename; updates child paths recursively |
| `serialize()` | `Record<string, FileNode>` without Map children |
| `deserializeFromNodes` | Restore from API/DB payload |
| `getAllFiles()` | `Map<path, content>` for preview |
| `viewFile`, `createFileWithParents`, `replaceInFile`, `insertInFile` | Tool command implementations |

## Serialization

`serialize()` strips `children` Maps to produce JSON-safe objects. Only path keys and metadata/content are stored. `deserializeFromNodes` sorts paths so parents are created before children.

## Client wrapper

[[concepts/virtual-fs]] — `FileSystemProvider` holds one instance, exposes `refreshTrigger`, and routes tool calls to mutations.

## Related

- [[concepts/ai-tools]]
- [[flows/tool-call-handling]]
- [[modules/chat-api]]

## Source references

- `raw/src/lib/file-system.ts`
- `raw/src/lib/contexts/file-system-context.tsx`
- `raw/src/lib/__tests__/file-system.test.ts`

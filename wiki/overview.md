---
title: UIGen Overview
category: overview
tags: [uigen, nextjs, ai, react]
updated: 2026-06-29
---

# UIGen Overview

UIGen is an AI-powered React component generator. Users describe UI in natural language; Claude writes JSX into a **virtual file system** (nothing written to disk during generation); a **live preview** renders the result in a sandboxed iframe.

## Repository layout

| Path | Purpose |
|------|---------|
| `raw/` | Next.js 15 application source |
| `wiki/` | This knowledge base (LLM-maintained) |
| `sources/` | Curated immutable docs and notes for ingest |
| `Agent.md.txt` | Wiki schema and agent workflows |

## Core loop

1. User sends a message in [[components/chat-interface]]
2. [[modules/chat-api]] calls Claude with the system prompt and serialized VFS
3. Claude invokes [[concepts/ai-tools]] to create or edit files
4. Client applies tool results to [[concepts/virtual-fs]]
5. [[components/preview-frame]] transpiles JSX and updates the iframe

See [[architecture/data-flow]] for the full diagram.

## Tech stack

| Layer | Technology |
|-------|------------|
| Framework | Next.js 15, React 19, TypeScript |
| Styling | Tailwind CSS v4, shadcn/ui |
| Database | SQLite + Prisma |
| AI | Anthropic Claude (Vercel AI SDK) |
| Preview | @babel/standalone, Blob URLs, esm.sh |
| Tests | Vitest, jsdom, React Testing Library |

Setup: `cd raw && npm run setup && npm run dev`

## App shell

`MainContent` composes the three-panel layout:

- Left: chat ([[components/chat-interface]])
- Right: preview or code view ([[components/preview-frame]], [[components/code-editor]] + FileTree)
- Providers: `FileSystemProvider` → `ChatProvider`

## Documentation map

| Start here | For… |
|------------|------|
| [[architecture/data-flow]] | System-wide picture |
| [[flows/component-generation]] | End-to-end generation |
| [[concepts/virtual-fs]] | How generated code is stored |
| [[concepts/anon-vs-authenticated]] | Persistence modes |
| [[index]] | Full page catalog |

## Related

- [[flows/component-generation]]
- [[concepts/anon-vs-authenticated]]
- [[modules/prisma-models]]
- [[sources/raw-readme]]

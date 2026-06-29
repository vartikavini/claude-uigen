---
title: raw/README Ingest Summary
category: sources
tags: [readme, setup, bootstrap]
sources: [raw/README.md, raw/CLAUDE.md]
updated: 2026-06-29
---

# raw/README Ingest Summary

Summary of the application README and CLAUDE.md ingested during wiki bootstrap.

## Product summary

UIGen generates React components from natural language. Features: live preview, virtual FS, Monaco editor, auth-based persistence, code export.

## Setup

```bash
cd raw
npm run setup   # install, prisma generate, migrate
npm run dev     # http://localhost:3000
```

Optional `ANTHROPIC_API_KEY` in `.env`. Placeholder or missing key → mock provider.

**Do not run `npm audit fix`** — dependencies are intentionally pinned.

## Architecture highlights (from CLAUDE.md)

- Chat API streams Claude with VFS-aware tools
- Client syncs tool calls to local VFS + preview refresh
- Babel + Blob URLs + import map for iframe preview
- JWT auth; SQLite via Prisma
- Tests: Vitest + jsdom, co-located `__tests__/`

## Wiki pages produced

This ingest primarily fed [[overview]], [[architecture/data-flow]], and all module/flow pages listed in [[index]].

## Related

- [[overview]]
- [[index]]

## Source references

- `raw/README.md`
- `raw/CLAUDE.md`

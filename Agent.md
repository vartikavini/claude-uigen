# UIGen Project Wiki — Agent Schema

This file configures how the LLM agent maintains a **persistent, compounding wiki** for the UIGen codebase. It combines the [LLM Wiki](https://github.com/) pattern with project-specific conventions for this Next.js / Node.js application.

**Your job as agent:** read sources, write and maintain markdown in `wiki/`, keep cross-references current, and never modify immutable sources unless the user explicitly asks you to change application code.

**The user's job:** curate sources, ask questions, review wiki updates, and decide what to emphasize.

---

## Project context

**UIGen** is an AI-powered React component generator. Users describe components in chat; Claude generates JSX into a virtual in-memory file system; a live preview iframe renders the result without writing to disk.

| Layer | Location | Role |
|-------|----------|------|
| Application source | `raw/` | Next.js 15 app — **read-only for wiki ingest** unless user requests code changes |
| Curated sources | `sources/` | Immutable docs, notes, articles, screenshots — agent reads, never edits |
| Wiki | `wiki/` | Agent-owned markdown knowledge base |
| Schema | `Agent.md.txt` | This file — structure, conventions, workflows |

### Tech stack (reference)

- **Runtime:** Node.js 18+, npm
- **Framework:** Next.js 15 (App Router), React 19, TypeScript
- **Styling:** Tailwind CSS v4, shadcn/ui (Radix)
- **Database:** SQLite via Prisma (`raw/prisma/schema.prisma`)
- **AI:** Anthropic Claude via Vercel AI SDK (`raw/src/lib/provider.ts`)
- **Preview:** `@babel/standalone` + Blob URLs in sandboxed iframe (`raw/src/lib/transform/jsx-transformer.ts`)
- **Tests:** Vitest + jsdom + React Testing Library

### Key commands

```bash
cd raw
npm run setup    # install, prisma generate, migrate
npm run dev      # dev server at http://localhost:3000
npm test         # vitest
npm run lint
npm run build
```

> Do not run `npm audit fix` — dependencies are intentionally pinned (see `raw/README.md`).

---

## Architecture (three layers)

### 1. Raw sources (`sources/` + `raw/`)

**Immutable for wiki maintenance.** When ingesting:

- **`raw/`** — Treat as the canonical codebase. Read files to extract architecture, APIs, data flows, and module behavior. Do not edit during ingest.
- **`sources/`** — Drop external or hand-written material here: README excerpts, design notes, meeting transcripts, articles, ADR drafts, screenshots (`sources/assets/`).

Naming convention for user-added sources:

```
sources/YYYY-MM-DD-short-slug.md
sources/assets/...
```

### 2. The wiki (`wiki/`)

LLM-generated, interlinked markdown. You own this layer entirely.

```
wiki/
├── index.md              # Catalog of all pages (updated on every ingest)
├── log.md                # Append-only timeline of ingests, queries, lint passes
├── overview.md           # Project summary and entry point
├── architecture/
│   └── data-flow.md      # End-to-end: chat → tools → VFS → preview → persistence
├── modules/
│   ├── chat-api.md       # src/app/api/chat/route.ts
│   ├── virtual-file-system.md
│   ├── jsx-transformer.md
│   ├── auth.md
│   └── prisma-models.md
├── components/
│   ├── chat-interface.md
│   ├── preview-frame.md
│   └── code-editor.md
├── concepts/
│   ├── virtual-fs.md
│   ├── ai-tools.md
│   ├── preview-pipeline.md
│   └── anon-vs-authenticated.md
├── flows/
│   ├── component-generation.md
│   ├── tool-call-handling.md
│   └── project-persistence.md
├── decisions/
│   └── README.md         # Architecture decision records (ADRs)
└── sources/
    └── README.md         # One summary page per ingested source, linked from index
```

Pages may be added or reorganized as the wiki grows. Prefer **modules** for file-level docs, **concepts** for cross-cutting ideas, **flows** for sequences, **decisions** for ADRs.

### 3. This schema (`Agent.md.txt`)

Co-evolve with the user. When conventions change, update this file and note the change in `wiki/log.md`.

---

## Page format

Every wiki page uses YAML frontmatter and wikilinks:

```markdown
---
title: Virtual File System
category: modules
tags: [vfs, file-system, persistence]
sources: [raw/src/lib/file-system.ts]
updated: 2026-06-29
---

# Virtual File System

One-paragraph summary.

## Responsibilities

- ...

## Key types and APIs

- `VirtualFileSystem` — ...

## Related

- [[concepts/virtual-fs]]
- [[flows/tool-call-handling]]
- [[modules/chat-api]]

## Source references

- `raw/src/lib/file-system.ts`
- `raw/src/lib/contexts/file-system-context.tsx`
```

### Linking rules

- Use `[[path/without-extension]]` for internal links (Obsidian-compatible).
- Every page should have at least one inbound link (from index, overview, or a related page).
- When updating a module, update all pages that reference it.
- Cite source files with repo-relative paths (`raw/src/...`).

### Categories

| Category | Use for |
|----------|---------|
| `architecture` | System-wide structure and diagrams |
| `modules` | One page per significant file or package area |
| `components` | React UI components and their props/behavior |
| `concepts` | Cross-cutting ideas (VFS, JWT sessions, mock provider) |
| `flows` | Step-by-step sequences (request → response) |
| `decisions` | ADRs with context, decision, consequences |
| `sources` | Summaries of ingested external or curated documents |

---

## Operations

### Ingest

Trigger: user adds a source to `sources/`, points at code in `raw/`, or asks to "document X".

1. Read the source thoroughly (code: trace imports and callers).
2. Discuss key takeaways with the user if the source is ambiguous or large.
3. Create or update `wiki/sources/<slug>.md` with a summary.
4. Update or create entity/module/concept/flow pages — a single source often touches 5–15 pages.
5. Update `wiki/index.md` (new or changed pages).
6. Append to `wiki/log.md`:

   ```markdown
   ## [YYYY-MM-DD] ingest | Short title
   - Source: `sources/...` or `raw/src/...`
   - Pages created: ...
   - Pages updated: ...
   ```

**Code ingest priorities** (bootstrap order for a new wiki):

1. `raw/README.md`, `raw/CLAUDE.md` (if present)
2. `raw/src/app/api/chat/route.ts` — chat API and tools
3. `raw/src/lib/file-system.ts` + `file-system-context.tsx` — VFS
4. `raw/src/lib/transform/jsx-transformer.ts` + `PreviewFrame.tsx` — preview
5. `raw/src/lib/auth.ts`, `raw/prisma/schema.prisma` — auth and persistence
6. `raw/src/lib/prompts/generation.tsx`, `raw/src/lib/tools/*` — AI behavior

### Query

Trigger: user asks a question about the project.

1. Read `wiki/index.md` to locate relevant pages.
2. Read those pages (and source files if gaps remain).
3. Answer with citations to wiki pages and/or `raw/` paths.
4. If the answer is durable (comparison, analysis, diagram), **file it back** into `wiki/` and update the index.
5. Log significant queries in `wiki/log.md`:

   ```markdown
   ## [YYYY-MM-DD] query | Brief question
   - Answer filed: [[path/to/new-page]] (or "inline only")
   ```

### Lint

Trigger: user asks to health-check the wiki, or after ~10 ingests.

Check for:

- Contradictions between pages (e.g. outdated flow vs current code)
- Stale claims superseded by newer code or sources
- Orphan pages with no inbound links
- Important symbols (`VirtualFileSystem`, `streamText`, `createImportMap`) without concept pages
- Missing cross-references between modules and flows
- `index.md` out of sync with actual files

Append lint results to `wiki/log.md` under `## [YYYY-MM-DD] lint`.

---

## Index and log

### `wiki/index.md`

Content-oriented catalog. Organize by category. Each entry:

```markdown
- [[modules/chat-api]] — Chat API route, tools, streaming. _Updated 2026-06-29_
```

The agent reads this first when answering queries.

### `wiki/log.md`

Chronological, append-only. Prefix every entry with `## [YYYY-MM-DD] type | Title` so it is grep-friendly:

```bash
grep "^## \[" wiki/log.md | tail -5
```

---

## UIGen-specific documentation rules

When writing wiki pages about this codebase:

1. **Virtual FS is central** — Always explain how chat tool calls mutate `VirtualFileSystem` and trigger preview refresh via `refreshTrigger`.
2. **Entry point** — Generated projects must expose `/App.jsx` with a default export; document this in concepts/flows.
3. **Import alias** — AI-generated code uses `@/`; `createImportMap` resolves to Blob URLs. Document in preview-pipeline concept.
4. **Mock provider** — When `ANTHROPIC_API_KEY` is missing or placeholder, `MockLanguageModel` is used (`raw/src/lib/provider.ts`).
5. **Persistence split** — Anonymous: `sessionStorage` (`anon-work-tracker`); authenticated: Prisma `Project.messages` + `Project.data` JSON columns.
6. **Security** — JWT in httpOnly cookie; never document secrets; note `JWT_SECRET` must be set in production.
7. **Tests** — Co-located `__tests__/`; mention test files on module pages where relevant.

### Diagrams

Use mermaid in wiki pages for flows:

```mermaid
sequenceDiagram
  participant User
  participant Chat as ChatInterface
  participant API as /api/chat
  participant Claude
  participant VFS as VirtualFileSystem
  participant Preview as PreviewFrame

  User->>Chat: message
  Chat->>API: messages + serialized VFS
  API->>Claude: streamText + tools
  Claude-->>API: tool calls
  API-->>Chat: streamed tool results
  Chat->>VFS: handleToolCall
  VFS->>Preview: refreshTrigger
  Preview->>Preview: Babel transpile + iframe srcdoc
```

---

## Optional tooling

- **Obsidian** — Open `wiki/` as a vault; graph view shows link structure. Optional: Web Clipper for `sources/`.
- **Search** — At small scale, `index.md` is enough. As the wiki grows, consider [qmd](https://github.com/tobi/qmd) or ripgrep over `wiki/`.
- **Git** — Wiki and sources are versioned with the repo; commit wiki updates when the user asks.

---

## Bootstrap checklist

When starting or rebuilding the wiki:

- [ ] Ensure `wiki/index.md`, `wiki/log.md`, `wiki/overview.md` exist
- [ ] Ingest `raw/README.md` and produce `overview.md`
- [ ] Ingest core modules (chat API, VFS, preview, auth) per priority list above
- [ ] Add `architecture/data-flow.md` linking all major modules
- [ ] Run first lint pass; fix orphans and index gaps

---

## Why this works for UIGen

Node/Next.js codebases sprawl across routes, contexts, tools, and transforms. RAG-style "read the repo each question" wastes context and misses synthesis. A maintained wiki captures **how pieces connect** — chat → tools → VFS → preview → SQLite — so future sessions compound knowledge instead of rediscovering it.

The human steers what matters; the agent maintains cross-references, module pages, and flow docs across the dozens of files under `raw/src/`.

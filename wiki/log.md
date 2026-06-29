# UIGen Wiki Log

Append-only timeline of wiki activity. Entries use the format `## [YYYY-MM-DD] type | Title`.

## [2026-06-29] bootstrap | Wiki scaffold created

- Created wiki directory structure and `Agent.md.txt` schema for UIGen (Next.js / Node.js)

## [2026-06-29] ingest | Full codebase bootstrap

- Source: `raw/README.md`, `raw/CLAUDE.md`, core `raw/src/` modules
- Pages created:
  - [[architecture/data-flow]]
  - [[modules/chat-api]], [[modules/virtual-file-system]], [[modules/jsx-transformer]], [[modules/auth]], [[modules/prisma-models]]
  - [[components/chat-interface]], [[components/preview-frame]], [[components/code-editor]]
  - [[concepts/virtual-fs]], [[concepts/ai-tools]], [[concepts/preview-pipeline]], [[concepts/anon-vs-authenticated]]
  - [[flows/component-generation]], [[flows/tool-call-handling]], [[flows/project-persistence]]
  - [[sources/raw-readme]]
- Pages updated: [[overview]], [[index]], [[sources/README]]

## [2026-06-29] lint | Initial health check

- **Index sync:** All 18 content pages present and listed in [[index]]
- **Orphans:** None — every page has inbound links from index, overview, or related sections
- **Cross-references:** Modules ↔ flows ↔ concepts linked bidirectionally
- **Stale claims:** None flagged; ingested directly from current `raw/` source
- **Symbols covered:** `VirtualFileSystem`, `streamText`, `createImportMap`, `handleToolCall`, `getLanguageModel` — all documented
- **Gaps for future ingest:** ADRs ([[decisions/README]] empty), `HeaderActions`/export, auth server actions, `FileTree` detail page

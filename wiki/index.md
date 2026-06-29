# UIGen Wiki Index

Catalog of all wiki pages. The agent updates this file on every ingest.

## Overview

- [[overview]] — Project summary and navigation hub

## Architecture

- [[architecture/data-flow]] — End-to-end system flow (chat → tools → VFS → preview → persistence)

## Modules

- [[modules/chat-api]] — `/api/chat` route, streaming, AI tools
- [[modules/virtual-file-system]] — In-memory VFS and serialization
- [[modules/jsx-transformer]] — Babel transpile, import map, preview HTML
- [[modules/auth]] — JWT sessions and middleware
- [[modules/prisma-models]] — User and Project schema

## Components

- [[components/chat-interface]] — Chat UI and message handling
- [[components/preview-frame]] — Live preview iframe
- [[components/code-editor]] — Monaco editor and file tree

## Concepts

- [[concepts/virtual-fs]] — Virtual file system model
- [[concepts/ai-tools]] — `str_replace_editor` and `file_manager`
- [[concepts/preview-pipeline]] — Transpile → Blob URL → iframe
- [[concepts/anon-vs-authenticated]] — sessionStorage vs Prisma persistence

## Flows

- [[flows/component-generation]] — User prompt to rendered component
- [[flows/tool-call-handling]] — Server tool call to client VFS mutation
- [[flows/project-persistence]] — Save/load projects for auth and anon users

## Decisions

- [[decisions/README]] — Architecture decision records

## Sources

- [[sources/README]] — Ingested source document index
- [[sources/raw-readme]] — README and CLAUDE.md bootstrap summary

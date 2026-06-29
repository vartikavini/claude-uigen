---
title: Prisma Models
category: modules
tags: [prisma, sqlite, database, persistence]
sources: [raw/prisma/schema.prisma]
updated: 2026-06-29
---

# Prisma Models

SQLite database via Prisma. Generated client output: `raw/src/generated/prisma`.

## Schema

### User

| Field | Type | Notes |
|-------|------|-------|
| `id` | String (cuid) | Primary key |
| `email` | String | Unique |
| `password` | String | Hashed |
| `projects` | Project[] | One-to-many |

### Project

| Field | Type | Notes |
|-------|------|-------|
| `id` | String (cuid) | Used in URL `/[projectId]` |
| `name` | String | Display name |
| `userId` | String? | Owner FK |
| `messages` | String | JSON array of chat messages, default `"[]"` |
| `data` | String | JSON serialized VFS nodes, default `"{}"` |

## JSON columns

Both `messages` and `data` are stored as **strings** containing JSON:

- `messages` — Vercel AI SDK message format, updated in chat `onFinish`
- `data` — output of `VirtualFileSystem.serialize()`

## Routing behavior

- Authenticated home (`raw/src/app/page.tsx`) redirects to latest project or creates one
- `raw/src/app/[projectId]/page.tsx` loads project and passes `messages` + `data` to `MainContent`

## Commands

```bash
cd raw
npm run setup    # migrate + generate client
npm run db:reset # destructive reset
```

## Related

- [[flows/project-persistence]]
- [[concepts/anon-vs-authenticated]]
- [[modules/auth]]

## Source references

- `raw/prisma/schema.prisma`
- `raw/src/lib/prisma.ts`
- `raw/src/actions/get-project.ts`
- `raw/src/actions/create-project.ts`

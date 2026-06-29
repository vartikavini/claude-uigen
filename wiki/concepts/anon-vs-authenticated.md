---
title: Anonymous vs Authenticated
category: concepts
tags: [auth, persistence, session]
sources: [raw/src/lib/anon-work-tracker.ts, raw/src/app/page.tsx]
updated: 2026-06-29
---

# Anonymous vs Authenticated

UIGen supports two usage modes with different persistence and routing behavior.

## Comparison

| Aspect | Anonymous | Authenticated |
|--------|-----------|---------------|
| Home route | `MainContent` without project | Redirect to latest `/[projectId]` |
| Chat + VFS save | `sessionStorage` | Prisma `Project` rows |
| `projectId` in chat | undefined | set from loaded project |
| API save on finish | skipped (no projectId) | messages + data updated |
| Sign-up promotion | anon work can be migrated | N/A |

## Anonymous persistence

`raw/src/lib/anon-work-tracker.ts`:

- `uigen_has_anon_work` — flag in sessionStorage
- `uigen_anon_data` — JSON `{ messages, fileSystemData }`

Updated by `ChatProvider` when `!projectId && messages.length > 0`.

## Authenticated persistence

- Project created on first login if none exist
- Each chat completion (`onFinish`) writes to DB when session valid
- Project page loads `initialMessages` and `initialData` into providers

## Mock provider

When `ANTHROPIC_API_KEY` is missing or placeholder, [[modules/chat-api]] uses `MockLanguageModel` — works for both modes without API cost.

## Security

- JWT in httpOnly cookie ([[modules/auth]])
- Project updates scoped by `userId` in Prisma `where` clause
- Set `JWT_SECRET` in production

## Related

- [[flows/project-persistence]]
- [[modules/prisma-models]]
- [[modules/auth]]

## Source references

- `raw/src/lib/anon-work-tracker.ts`
- `raw/src/app/page.tsx`
- `raw/src/app/[projectId]/page.tsx`
- `raw/src/app/api/chat/route.ts`

---
title: Project Persistence Flow
category: flows
tags: [persistence, prisma, auth]
sources: [raw/src/app/api/chat/route.ts, raw/src/actions/create-project.ts]
updated: 2026-06-29
---

# Project Persistence Flow

How chat history and generated files are saved and restored.

## Authenticated lifecycle

### 1. Project creation

- First login with no projects → `createProject` with empty messages/data
- Redirect to `/{projectId}`

### 2. Load

`ProjectPage` fetches project via `getProject(projectId)`:

- Parses `messages` JSON → `ChatProvider initialMessages`
- Parses `data` JSON → `FileSystemProvider initialData`

### 3. Save (on chat finish)

In `/api/chat` `onFinish`:

```typescript
await prisma.project.update({
  where: { id: projectId, userId: session.userId },
  data: {
    messages: JSON.stringify(allMessages),
    data: JSON.stringify(fileSystem.serialize()),
  },
});
```

Requires valid session; silently logs if unauthenticated.

### 4. Access control

`getProject` verifies ownership; failures redirect to `/`.

## Anonymous lifecycle

### During session

`ChatProvider` effect calls `setHasAnonWork(messages, fileSystem.serialize())` when messages exist and no `projectId`.

### Storage keys

- `uigen_has_anon_work`
- `uigen_anon_data`

### Promotion

On sign-up/sign-in, auth flows can read anon data and attach to a new Project (see auth components and actions).

## What is not persisted

- Anonymous work survives only until tab/session cleared
- Manual code edits persist to VFS immediately but anon users rely on sessionStorage sync (not per-keystroke DB writes)
- Server VFS instance is ephemeral per request

## Related

- [[concepts/anon-vs-authenticated]]
- [[modules/prisma-models]]
- [[modules/auth]]

## Source references

- `raw/src/app/api/chat/route.ts`
- `raw/src/actions/create-project.ts`
- `raw/src/actions/get-project.ts`
- `raw/src/lib/anon-work-tracker.ts`

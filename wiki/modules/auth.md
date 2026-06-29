---
title: Authentication
category: modules
tags: [auth, jwt, session, cookies]
sources: [raw/src/lib/auth.ts, raw/src/middleware.ts]
updated: 2026-06-29
---

# Authentication

JWT-based sessions stored in an httpOnly cookie. Used for project ownership, chat persistence, and protecting select API routes.

## Responsibilities

- Create, verify, and delete session cookies
- Expose `getSession()` for server components/actions
- Expose `verifySession(request)` for middleware

## Session payload

```typescript
interface SessionPayload {
  userId: string;
  email: string;
  expiresAt: Date;
}
```

## Cookie settings

| Property | Value |
|----------|-------|
| Name | `auth-token` |
| Algorithm | HS256 (jose) |
| TTL | 7 days |
| `httpOnly` | true |
| `secure` | production only |
| `sameSite` | lax |

## Security notes

- `JWT_SECRET` defaults to `"development-secret-key"` when unset — **must be set in production**
- Never document or commit real secrets
- Password hashing lives in server actions (not in this module)

## Middleware

`raw/src/middleware.ts` returns 401 for unauthenticated access to:

- `/api/projects`
- `/api/filesystem`

Chat API (`/api/chat`) is not middleware-gated; it checks session only inside `onFinish` for saves.

## Related

- [[concepts/anon-vs-authenticated]]
- [[flows/project-persistence]]
- [[modules/prisma-models]]

## Source references

- `raw/src/lib/auth.ts`
- `raw/src/middleware.ts`
- `raw/src/hooks/use-auth.ts`
- `raw/src/components/auth/`

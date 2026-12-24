<!-- quirq-wiki-generated repo=chat dir=src/app/api/conversations/[id] -->

# chat / src/app/api/conversations/[id]

Source: [src/app/api/conversations/[id]](https://github.com/quirq-ai/chat/tree/main/src/app/api/conversations/[id]) in [chat](https://github.com/quirq-ai/chat).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### route.ts

type Ctx = { params: Promise }; const unauthorized = () => Response.json({ error: "Sign in
first." }, { status: 401 }); const notFound = () => Response.json({ error: "No such
conversation." }, { status: 404 }) Notable exports: `GET`, `PATCH`, `DELETE`.

[`src/app/api/conversations/[id]/route.ts`](https://github.com/quirq-ai/chat/blob/main/src/app/api/conversations/[id]/route.ts) · code · 1310 bytes

_Generated 2026-12-24 12:52 UTC from `main`._

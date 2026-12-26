<!-- quirq-wiki-generated repo=chat dir=src/app/api/chat/approve -->

# chat / src/app/api/chat/approve

Source: [src/app/api/chat/approve](https://github.com/quirq-ai/chat/tree/main/src/app/api/chat/approve) in [chat](https://github.com/quirq-ai/chat).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### route.ts

POST /api/chat/approve {id, decision: "allow" | "always" | "deny"}: the person's answer to a
connector tool that asked first, for the answer that is waiting on it (lib/approvals).
Notable exports: `POST`.

[`src/app/api/chat/approve/route.ts`](https://github.com/quirq-ai/chat/blob/main/src/app/api/chat/approve/route.ts) · code · 901 bytes

_Generated 2026-12-26 12:00 UTC from `main`._

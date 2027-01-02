<!-- quirq-wiki-generated repo=chat dir=src/app/api/admin/plan-requests/[id] -->

# chat / src/app/api/admin/plan-requests/[id]

Source: [src/app/api/admin/plan-requests/[id]](https://github.com/quirq-ai/chat/tree/main/src/app/api/admin/plan-requests/[id]) in [chat](https://github.com/quirq-ai/chat).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### route.ts

For the admin dashboard, with the write token: {decision: "approve" | "decline", by,
reply?}. Approving moves the user to the requested plan first (their metadata and every
key's plan claim), then records the decision. Notable exports: `POST`.

[`src/app/api/admin/plan-requests/[id]/route.ts`](https://github.com/quirq-ai/chat/blob/main/src/app/api/admin/plan-requests/[id]/route.ts) · code · 1611 bytes

_Generated 2027-01-02 12:42 UTC from `main`._

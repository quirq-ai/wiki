<!-- quirq-wiki-generated repo=chat dir=src/app/api/conversations -->

# chat / src/app/api/conversations

Source: [src/app/api/conversations](https://github.com/quirq-ai/chat/tree/main/src/app/api/conversations) in [chat](https://github.com/quirq-ai/chat).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### route.ts

export async function GET() { const { userId } = await auth(); if (!userId) return
Response.json({ error: "Sign in first." }, { status: 401 }); return Response.json({
conversations: listConversations(userId) }); } Notable exports: `GET`.

[`src/app/api/conversations/route.ts`](https://github.com/quirq-ai/chat/blob/main/src/app/api/conversations/route.ts) · code · 312 bytes

_Generated 2026-12-21 13:39 UTC from `main`._

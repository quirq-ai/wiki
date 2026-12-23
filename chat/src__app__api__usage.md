<!-- quirq-wiki-generated repo=chat dir=src/app/api/usage -->

# chat / src/app/api/usage

Source: [src/app/api/usage](https://github.com/quirq-ai/chat/tree/main/src/app/api/usage) in [chat](https://github.com/quirq-ai/chat).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### route.ts

export async function GET() { const { userId } = await auth(); if (!userId) return
Response.json({ error: "Sign in first." }, { status: 401 }); try { try { return
Response.json(await usageFor(await keyFor(userId))); } catch (e) { if (!(e instanceof
GatewayError && e.status === 401)) throw e; return Response.json(await usageFor(await
keyFor(userId, true))); } Notable exports: `GET`.

[`src/app/api/usage/route.ts`](https://github.com/quirq-ai/chat/blob/main/src/app/api/usage/route.ts) · code · 676 bytes

_Generated 2026-12-23 12:46 UTC from `main`._

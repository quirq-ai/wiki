<!-- quirq-wiki-generated repo=chat dir=src/app/api/models -->

# chat / src/app/api/models

Source: [src/app/api/models](https://github.com/quirq-ai/chat/tree/main/src/app/api/models) in [chat](https://github.com/quirq-ai/chat).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### route.ts

export async function GET() { const { userId } = await auth(); if (!userId) return
Response.json({ error: "Sign in first." }, { status: 401 }); try { let models: string[]; try
{ models = await listModels(await keyFor(userId)); } catch (e) { if (!(e instanceof
GatewayError && e.status === 401)) throw e; models = await listModels(await keyFor(userId,
true)); } Notable exports: `GET`.

[`src/app/api/models/route.ts`](https://github.com/quirq-ai/chat/blob/main/src/app/api/models/route.ts) · code · 1003 bytes

_Generated 2026-12-22 13:02 UTC from `main`._

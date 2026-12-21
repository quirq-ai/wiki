<!-- quirq-wiki-generated repo=chat dir=src/app/api/voice/session -->

# chat / src/app/api/voice/session

Source: [src/app/api/voice/session](https://github.com/quirq-ai/chat/tree/main/src/app/api/voice/session) in [chat](https://github.com/quirq-ai/chat).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### route.ts

/** A single-use secret (valid for a minute) for the browser to open the realtime voice API
with. */ export async function POST(req: Request) { const { userId } = await auth(); if
(!userId) return Response.json({ error: "Sign in first." }, { status: 401 }); const body =
(await req.json().catch(() => ({}))) as { conversationId?: unknown; timeZone?: unknown }
Notable exports: `POST`.

[`src/app/api/voice/session/route.ts`](https://github.com/quirq-ai/chat/blob/main/src/app/api/voice/session/route.ts) · code · 1619 bytes

_Generated 2026-12-21 13:39 UTC from `main`._

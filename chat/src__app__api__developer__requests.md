<!-- quirq-wiki-generated repo=chat dir=src/app/api/developer/requests -->

# chat / src/app/api/developer/requests

Source: [src/app/api/developer/requests](https://github.com/quirq-ai/chat/tree/main/src/app/api/developer/requests) in [chat](https://github.com/quirq-ai/chat).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### route.ts

/** The owner's latest requests at the gateway, 50 at a time: ?owner=&before=&errors=1 */
export async function GET(req: Request) { try { const userId = await signedIn(); const q =
new URL(req.url).searchParams; const owner = await ownerFor(userId, q.get("owner")); const
before = Number(q.get("before")) || undefined; const page = await asOwner( owner, (k) =>
Notable exports: `GET`.

[`src/app/api/developer/requests/route.ts`](https://github.com/quirq-ai/chat/blob/main/src/app/api/developer/requests/route.ts) · code · 845 bytes

_Generated 2027-01-02 12:42 UTC from `main`._

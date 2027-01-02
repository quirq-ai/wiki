<!-- quirq-wiki-generated repo=chat dir=src/app/api/developer/usage -->

# chat / src/app/api/developer/usage

Source: [src/app/api/developer/usage](https://github.com/quirq-ai/chat/tree/main/src/app/api/developer/usage) in [chat](https://github.com/quirq-ai/chat).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### route.ts

/** The owner's usage and limits; usage null: a team with no keys yet. */ export async
function GET(req: Request) { try { const userId = await signedIn(); const owner = await
ownerFor(userId, new URL(req.url).searchParams.get("owner")); const usage = await
asOwner(owner, usageFor, null); return Response.json({ usage }, { headers: noStore }); }
catch (e) { re Notable exports: `GET`.

[`src/app/api/developer/usage/route.ts`](https://github.com/quirq-ai/chat/blob/main/src/app/api/developer/usage/route.ts) · code · 617 bytes

_Generated 2027-01-02 12:42 UTC from `main`._

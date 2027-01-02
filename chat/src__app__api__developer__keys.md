<!-- quirq-wiki-generated repo=chat dir=src/app/api/developer/keys -->

# chat / src/app/api/developer/keys

Source: [src/app/api/developer/keys](https://github.com/quirq-ai/chat/tree/main/src/app/api/developer/keys) in [chat](https://github.com/quirq-ai/chat).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### route.ts

/** The owner's keys, each with its requests and tokens in the last 30 days. */ export async
function GET(req: Request) { try { const userId = await signedIn(); const owner = await
ownerFor(userId, new URL(req.url).searchParams.get("owner")); const [keys, use] = await
Promise.all([listKeys(owner), asOwner(owner, (k) => keyUseFor(k, 30), []).catch(() => null)
Notable exports: `GET`, `POST`.

[`src/app/api/developer/keys/route.ts`](https://github.com/quirq-ai/chat/blob/main/src/app/api/developer/keys/route.ts) · code · 1920 bytes

_Generated 2027-01-02 12:42 UTC from `main`._

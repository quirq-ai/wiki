<!-- quirq-wiki-generated repo=chat dir=src/app/api/developer/keys/[id] -->

# chat / src/app/api/developer/keys/[id]

Source: [src/app/api/developer/keys/[id]](https://github.com/quirq-ai/chat/tree/main/src/app/api/developer/keys/[id]) in [chat](https://github.com/quirq-ai/chat).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### route.ts

export async function DELETE(req: Request, { params }: { params: Promise }) { try { const
userId = await signedIn(); const owner = await ownerFor(userId, new
URL(req.url).searchParams.get("owner"), true); await revokeKey(userId, owner, (await
params).id); return Response.json({ ok: true }); } catch (e) { return failure(e, "revoke the
key"); } } Notable exports: `DELETE`.

[`src/app/api/developer/keys/[id]/route.ts`](https://github.com/quirq-ai/chat/blob/main/src/app/api/developer/keys/[id]/route.ts) · code · 504 bytes

_Generated 2027-01-02 12:42 UTC from `main`._

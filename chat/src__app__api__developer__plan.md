<!-- quirq-wiki-generated repo=chat dir=src/app/api/developer/plan -->

# chat / src/app/api/developer/plan

Source: [src/app/api/developer/plan](https://github.com/quirq-ai/chat/tree/main/src/app/api/developer/plan) in [chat](https://github.com/quirq-ai/chat).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### route.ts

/** The user's plan and their latest request to change it. */ export async function GET() {
try { const userId = await signedIn(); const user = await currentUser(); return
Response.json({ plan: planOf(user?.publicMetadata), request: latestPlanRequest(userId) }, {
headers: noStore }); } catch (e) { return failure(e, "read your plan"); } } Notable exports:
`GET`, `POST`, `DELETE`.

[`src/app/api/developer/plan/route.ts`](https://github.com/quirq-ai/chat/blob/main/src/app/api/developer/plan/route.ts) · code · 1901 bytes

_Generated 2027-01-02 12:42 UTC from `main`._

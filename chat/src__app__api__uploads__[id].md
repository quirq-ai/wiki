<!-- quirq-wiki-generated repo=chat dir=src/app/api/uploads/[id] -->

# chat / src/app/api/uploads/[id]

Source: [src/app/api/uploads/[id]](https://github.com/quirq-ai/chat/tree/main/src/app/api/uploads/[id]) in [chat](https://github.com/quirq-ai/chat).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### route.ts

GET /api/uploads/<id>: a photo or clip, only for the person who sent it (?poster: a clip's
still). Answers byte ranges, which browsers use to play and seek video (Safari plays nothing
without them). DELETE /api/uploads/<id>: takes back an upload that hasn't been sent yet.
Notable exports: `GET`, `DELETE`.

[`src/app/api/uploads/[id]/route.ts`](https://github.com/quirq-ai/chat/blob/main/src/app/api/uploads/[id]/route.ts) · code · 2504 bytes

_Generated 2027-01-01 14:01 UTC from `main`._

<!-- quirq-wiki-generated repo=chat dir=src/app/api/uploads -->

# chat / src/app/api/uploads

Source: [src/app/api/uploads](https://github.com/quirq-ai/chat/tree/main/src/app/api/uploads) in [chat](https://github.com/quirq-ai/chat).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### route.ts

POST /api/uploads: a photo or clip for the next message (multipart: file, name, and for
clips also poster (a JPEG still), width, height, duration, fullDuration). The browser has
already made it small (components/Attachments). Answers {attachment}; the message names it
in /api/chat's `attachments`. A clip's speech is written down here, once, so it is ready
when the question is sent.

[`src/app/api/uploads/route.ts`](https://github.com/quirq-ai/chat/blob/main/src/app/api/uploads/route.ts) · code · 2347 bytes

_Generated 2027-01-02 12:42 UTC from `main`._

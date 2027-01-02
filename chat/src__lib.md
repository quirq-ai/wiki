<!-- quirq-wiki-generated repo=chat dir=src/lib -->

# chat / src/lib

Source: [src/lib](https://github.com/quirq-ai/chat/tree/main/src/lib) in [chat](https://github.com/quirq-ai/chat).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### admin.ts

/** * The token the admin dashboard sends to /api/admin/* to read. Changes (plans) take the
write token below. CHAT_ADMIN_TOKEN if set, else derived from the Clerk * secret key (HKDF-
SHA256), so the dashboard, which holds the same key, needs no second secret. The gateway *
derives its own with "gateway" in place of "chat" (inference repo, gateway/app.py admi
Notable exports: `adminToken`, `adminRefusal`.

[`src/lib/admin.ts`](https://github.com/quirq-ai/chat/blob/main/src/lib/admin.ts) · code · 1548 bytes

### approvals.ts

A connector's tool that may change something waits for the person to say yes in the chat.
The answer stream stays open meanwhile; the browser posts the decision to /api/chat/approve,
which hands it to the waiting answer here. Held in memory (on globalThis, shared by all
routes): the app runs as one process. An answer that is stopped, or a reload, ends the wait
(the tool doesn't run). Notable exports: `waitForDecision`, `decide`, `Decision`, `Outcome`.

[`src/lib/approvals.ts`](https://github.com/quirq-ai/chat/blob/main/src/lib/approvals.ts) · code · 1802 bytes

### attachments.ts

Photos and clips sent with chat messages: the files, on the app's disk, and their rows
(lib/db). The browser makes them small first (components/Attachments): photos become JPEGs
at most PHOTO_EDGE on the longer side (which also drops their location data), clips become
MP4s at most CLIP_EDGE and MAX_CLIP_SECONDS. A file is uploaded as soon as it is picked and
kept here, not yet on a message; sending the message joins it.

[`src/lib/attachments.ts`](https://github.com/quirq-ai/chat/blob/main/src/lib/attachments.ts) · code · 15108 bytes

### db.ts

Conversations and messages, in one SQLite file under DATA_DIR (a persistent disk on
Launchpad). Every query is scoped by the signed-in user's id, so one user can never read
another's chats. Notable exports: `database`, `listConversations`, `getConversation`,
`createConversation`, `renameConversation`, `deleteConversation`, `addMessage`,
`dropTrailingAnswers`, and 26 more.

[`src/lib/db.ts`](https://github.com/quirq-ai/chat/blob/main/src/lib/db.ts) · code · 18895 bytes

### developer-route.ts

What every /api/developer route shares: who is asking, and errors as JSON the page can show.
Notable exports: `signedIn`, `failure`, `asOwner`, `noStore`.

[`src/lib/developer-route.ts`](https://github.com/quirq-ai/chat/blob/main/src/lib/developer-route.ts) · code · 1388 bytes

### developer.ts

The Developers page's server side: whose keys (the user's own, or a team's they belong to),
making and revoking inference keys, and plans. Keys are Clerk API keys with the scope
`inference`; the gateway checks them with Clerk. A key's secret leaves this server once, in
the answer that made it. Notable exports: `ownersOf`, `ownerFor`, `listKeys`, `createKey`,
`revokeKey`, `readingKey`, `setPlan`, `DevError`, and 5 more.

[`src/lib/developer.ts`](https://github.com/quirq-ai/chat/blob/main/src/lib/developer.ts) · code · 8688 bytes

### inference.ts

The inference gateway: an OpenAI-compatible API (chat completions, models) that takes the
user's key. Notable exports: `supportsTools`, `markNoTools`, `gatewayFetch`, `errorOf`,
`listModels`, `titleFor`, `usageFor`, `listAllModels`, and 16 more.

[`src/lib/inference.ts`](https://github.com/quirq-ai/chat/blob/main/src/lib/inference.ts) · code · 10147 bytes

### key.ts

Each user chats with their own inference key, a Clerk API key the gateway accepts (scope
`inference`). On sign-in the app reuses the key the user already has (its own first), or
makes one. The secret stays on the server: it is kept in memory only and never sent to the
browser. Notable exports: `planOf`, `keyFor`, `SCOPE`, `KEY_NAME`.

[`src/lib/key.ts`](https://github.com/quirq-ai/chat/blob/main/src/lib/key.ts) · code · 2495 bytes

### media-limits.ts

Limits for photos and clips in the chat, shared by the browser (which prepares the files)
and the server (which checks them). No Node imports here: the browser bundles this file.
Notable exports: `MAX_PER_MESSAGE`, `MAX_CLIPS_PER_MESSAGE`, `MAX_CLIP_SECONDS`,
`PHOTO_EDGE`, `CLIP_EDGE`, `CLIP_FPS`, `MAX_PHOTO_BYTES`, `MAX_CLIP_BYTES`, and 4 more.

[`src/lib/media-limits.ts`](https://github.com/quirq-ai/chat/blob/main/src/lib/media-limits.ts) · code · 1398 bytes

### origin.ts

The address people reach the app at, for links that leave it and come back (a connector's
sign-in). APP_URL if set; otherwise the request's own host, as the proxy in front of the app
forwards it. Notable exports: `originOf`, `callbackUrl`.

[`src/lib/origin.ts`](https://github.com/quirq-ai/chat/blob/main/src/lib/origin.ts) · code · 765 bytes

### secrets.ts

Secrets kept in the database (a connector's OAuth tokens or key) are sealed with
AES-256-GCM, bound to the row they belong to, so a copy of the database file alone gives
nothing away. The key is SECRETS_KEY (32 bytes, hex or base64) if set; otherwise it is
derived from CLERK_SECRET_KEY, so a deployment needs no new setting.

[`src/lib/secrets.ts`](https://github.com/quirq-ai/chat/blob/main/src/lib/secrets.ts) · code · 2309 bytes

### sound.ts

A clip's sound track on its own, for speech-to-text. Only the sound needs to reach the
gateway, and it is a small part of a clip: a 30 MB phone clip carries about 250 KB of sound.
Sending the whole clip took seconds, because the app reaches the gateway over the internet
at about 1-2 MB/s.

[`src/lib/sound.ts`](https://github.com/quirq-ai/chat/blob/main/src/lib/sound.ts) · code · 2762 bytes

### voice.ts

Voice mode: the browser talks to the gateway's realtime API (/v1/realtime) directly, so
speech takes the shortest path to the GPU. This server only mints a single-use client secret
for it, with the user's own key, and saves each finished exchange in the conversation.
Notable exports: `voiceInstructions`, `mintVoiceSession`, `VOICE_MODEL`, `VoiceSession`.
Marked `'use client'` so it runs in the browser.

[`src/lib/voice.ts`](https://github.com/quirq-ai/chat/blob/main/src/lib/voice.ts) · code · 2737 bytes

_Generated 2027-01-02 12:42 UTC from `main`._

<!-- quirq-wiki-generated repo=chat dir=src/lib -->

# chat / src/lib

Source: [src/lib](https://github.com/quirq-ai/chat/tree/main/src/lib) in [chat](https://github.com/quirq-ai/chat).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### admin.ts

/** * The token the admin dashboard sends to /api/admin/*. CHAT_ADMIN_TOKEN if set, else
derived from the Clerk * secret key (HKDF-SHA256), so the dashboard, which holds the same
key, needs no second secret. The gateway * derives its own with "gateway" in place of "chat"
(inference repo, gateway/app.py admin_token_for). */ export function adminToken(): strin
Notable exports: `adminToken`, `adminRefusal`.

[`src/lib/admin.ts`](https://github.com/quirq-ai/chat/blob/main/src/lib/admin.ts) · code · 1298 bytes

### approvals.ts

A connector's tool that may change something waits for the person to say yes in the chat.
The answer stream stays open meanwhile; the browser posts the decision to /api/chat/approve,
which hands it to the waiting answer here. Held in memory (on globalThis, shared by all
routes): the app runs as one process. An answer that is stopped, or a reload, ends the wait
(the tool doesn't run). Notable exports: `waitForDecision`, `decide`, `Decision`, `Outcome`.

[`src/lib/approvals.ts`](https://github.com/quirq-ai/chat/blob/main/src/lib/approvals.ts) · code · 1802 bytes

### db.ts

Conversations and messages, in one SQLite file under DATA_DIR (a persistent disk on
Launchpad). Every query is scoped by the signed-in user's id, so one user can never read
another's chats. Notable exports: `database`, `listConversations`, `getConversation`,
`createConversation`, `renameConversation`, `deleteConversation`, `addMessage`,
`dropTrailingAnswers`, and 15 more.

[`src/lib/db.ts`](https://github.com/quirq-ai/chat/blob/main/src/lib/db.ts) · code · 11384 bytes

### inference.ts

The inference gateway: an OpenAI-compatible API (chat completions, models) that takes the
user's key. Notable exports: `supportsTools`, `markNoTools`, `gatewayFetch`, `errorOf`,
`listModels`, `titleFor`, `usageFor`, `GatewayError`, and 6 more.

[`src/lib/inference.ts`](https://github.com/quirq-ai/chat/blob/main/src/lib/inference.ts) · code · 6052 bytes

### key.ts

Each user chats with their own inference key, a Clerk API key the gateway accepts (scope
`inference`). On sign-in the app reuses the key the user already has (its own first), or
makes one. The secret stays on the server: it is kept in memory only and never sent to the
browser. Notable exports: `planOf`, `keyFor`, `SCOPE`, `KEY_NAME`.

[`src/lib/key.ts`](https://github.com/quirq-ai/chat/blob/main/src/lib/key.ts) · code · 2292 bytes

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

### voice.ts

Voice mode: the browser talks to the gateway's realtime API (/v1/realtime) directly, so
speech takes the shortest path to the GPU. This server only mints a single-use client secret
for it, with the user's own key, and saves each finished exchange in the conversation.
Notable exports: `voiceInstructions`, `mintVoiceSession`, `VOICE_MODEL`, `VoiceSession`.
Marked `'use client'` so it runs in the browser.

[`src/lib/voice.ts`](https://github.com/quirq-ai/chat/blob/main/src/lib/voice.ts) · code · 2495 bytes

_Generated 2026-12-20 11:16 UTC from `main`._

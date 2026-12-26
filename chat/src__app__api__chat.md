<!-- quirq-wiki-generated repo=chat dir=src/app/api/chat -->

# chat / src/app/api/chat

Source: [src/app/api/chat](https://github.com/quirq-ai/chat/tree/main/src/app/api/chat) in [chat](https://github.com/quirq-ai/chat).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### route.ts

POST /api/chat: ask the model and stream its answer back as NDJSON events, one JSON object a
line: start {conversationId, title, created} reasoning {text} text {text} tool_call {round,
id, name, args, label, connector?} tool_result {id, ok, result, approval?} approval {id,
approvalId} ping {} wait {seconds} done {messageId, status} title {title} error {message}
The question is saved first; the answer is saved when it ends, also when it was stopped

[`src/app/api/chat/route.ts`](https://github.com/quirq-ai/chat/blob/main/src/app/api/chat/route.ts) · code · 17137 bytes

_Generated 2026-12-26 12:00 UTC from `main`._

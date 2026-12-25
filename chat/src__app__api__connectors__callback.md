<!-- quirq-wiki-generated repo=chat dir=src/app/api/connectors/callback -->

# chat / src/app/api/connectors/callback

Source: [src/app/api/connectors/callback](https://github.com/quirq-ai/chat/tree/main/src/app/api/connectors/callback) in [chat](https://github.com/quirq-ai/chat).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### route.ts

GET /api/connectors/callback?code&state: where a connector's sign-in comes back to. Checks
that the sign-in was started by the person who is signed in here, trades the code for
tokens, reads the connector's tools, then tells the app's window (and closes this one, when
it was opened for this). Notable exports: `GET`.

[`src/app/api/connectors/callback/route.ts`](https://github.com/quirq-ai/chat/blob/main/src/app/api/connectors/callback/route.ts) · code · 3111 bytes

_Generated 2026-12-25 12:43 UTC from `main`._

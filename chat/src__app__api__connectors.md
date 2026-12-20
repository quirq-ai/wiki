<!-- quirq-wiki-generated repo=chat dir=src/app/api/connectors -->

# chat / src/app/api/connectors

Source: [src/app/api/connectors](https://github.com/quirq-ai/chat/tree/main/src/app/api/connectors) in [chat](https://github.com/quirq-ai/chat).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### route.ts

GET /api/connectors: the user's connectors (never their keys or tokens). POST
/api/connectors {url, name?, headerName?, headerValue?}: add one and connect to it. The
answer has the connector, and signInUrl when the server wants the person to sign in first.
Notable exports: `GET`, `POST`.

[`src/app/api/connectors/route.ts`](https://github.com/quirq-ai/chat/blob/main/src/app/api/connectors/route.ts) · code · 1071 bytes

_Generated 2026-12-20 11:16 UTC from `main`._

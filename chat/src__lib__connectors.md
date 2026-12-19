<!-- quirq-wiki-generated repo=chat dir=src/lib/connectors -->

# chat / src/lib/connectors

Source: [src/lib/connectors](https://github.com/quirq-ai/chat/tree/main/src/lib/connectors) in [chat](https://github.com/quirq-ai/chat).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### client.ts

Talking to a connector's MCP server: connecting (Streamable HTTP, or the older HTTP+SSE
transport for servers that only have that), reading its tools, and calling one. Every
request goes through publicFetch, so a connector can only reach the public internet.
Connecting costs a few round trips (often 1-3 s), so an open connection is kept for a few
minutes after its last use and shared by that user's chats.

[`src/lib/connectors/client.ts`](https://github.com/quirq-ai/chat/blob/main/src/lib/connectors/client.ts) · code · 9559 bytes

### index.ts

Connectors: MCP servers a user adds, whose tools the model can then call, like the built-in
ones. - Adding one: the server's URL, and a key if it needs one. Without a key, a server
that asks for a sign-in gets one (OAuth): the person signs in on the server's own site, in a
window of their own. - The server's tools are read when it is added (and on Refresh) and
kept, so a chat doesn't wait for them. They go to the model named <connector>__<tool>.

[`src/lib/connectors/index.ts`](https://github.com/quirq-ai/chat/blob/main/src/lib/connectors/index.ts) · code · 16010 bytes

### oauth.ts

Signing in to a connector that asks for it (MCP authorization: OAuth 2.1 with PKCE). The SDK
does the protocol: it finds the server's authorization server, registers quirq chat there as
a client (dynamic client registration), and makes the sign-in URL. This keeps what it needs
between steps, sealed in the connector's row.

[`src/lib/connectors/oauth.ts`](https://github.com/quirq-ai/chat/blob/main/src/lib/connectors/oauth.ts) · code · 3735 bytes

### store.ts

Connectors as stored: one row per MCP server a user added, scoped by the user's id in every
query. Notable exports: `listConnectors`, `getConnector`, `countConnectors`,
`createConnector`, `updateConnector`, `deleteConnector`, `readSecret`, `changeSecret`, and
11 more.

[`src/lib/connectors/store.ts`](https://github.com/quirq-ai/chat/blob/main/src/lib/connectors/store.ts) · code · 8327 bytes

_Generated 2026-12-19 11:07 UTC from `main`._

<!-- quirq-wiki-generated repo=chat dir=e2e -->

# chat / e2e

Source: [e2e](https://github.com/quirq-ai/chat/tree/main/e2e) in [chat](https://github.com/quirq-ai/chat).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### connectors.mjs

End-to-end check of connectors (MCP servers), against the real Clerk instance and inference
gateway.

[`e2e/connectors.mjs`](https://github.com/quirq-ai/chat/blob/main/e2e/connectors.mjs) · code · 21421 bytes

### flow.mjs

End-to-end check against the real Clerk instance and the real inference gateway. Makes a
throwaway user, signs in as it, chats, and checks keys, usage, history, rename, delete, stop
and tool calls; then revokes the user's keys and deletes the user. Run: node --env-
file=.env.local e2e/flow.mjs <app url> <screenshot dir>.

[`e2e/flow.mjs`](https://github.com/quirq-ai/chat/blob/main/e2e/flow.mjs) · code · 14213 bytes

### mcp-servers.mjs

Small MCP servers for the connectors end-to-end test, all on 127.0.0.1 (run the app with
MCP_UNSAFE_ALLOW_ORIGINS set to them, or it refuses them as not on the public internet):
:9101/mcp "Notes": needs a sign-in (OAuth; its authorization server on :9102 lets anyone
in). list_notes and secret_word only read; add_note changes something, so the app asks
first. :9103/mcp "Keyed": needs the header X-Api-Key: test-key-123.

[`e2e/mcp-servers.mjs`](https://github.com/quirq-ai/chat/blob/main/e2e/mcp-servers.mjs) · code · 6012 bytes

### perf.mjs

Timings of answers on a running app, split into the model's turns and the tools' time: a
plain answer, the calculator, web searches and reading a page. Makes a throwaway Clerk user
like flow.mjs, deletes its chats, keys and the user at the end. Run: node --env-
file=.env.local e2e/perf.mjs <app url> [rounds of searches].

[`e2e/perf.mjs`](https://github.com/quirq-ai/chat/blob/main/e2e/perf.mjs) · code · 5957 bytes

_Generated 2026-12-19 11:07 UTC from `main`._

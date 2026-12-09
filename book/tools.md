<!-- quirq-wiki-generated repo=book dir=tools -->

# book / tools

Source: [tools](https://github.com/quirq-ai/book/tree/main/tools) in [book](https://github.com/quirq-ai/book).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### agent.mjs

Tiny client for the booking page's agent API. Claude's 10-minute monitor runs it.

[`tools/agent.mjs`](https://github.com/quirq-ai/book/blob/main/tools/agent.mjs) · code · 3319 bytes

### setup.mjs

const tokenFile = new URL('../config/agent-token', import.meta.url); const configFile = new
URL('../config/booking.json', import.meta.url); const example = new
URL('../config/booking.example.json', import.meta.url); if (!fs.existsSync(tokenFile))
fs.writeFileSync(tokenFile, crypto.randomBytes(32).toString('base64url') + '\n', { mode:
0o600, flag: 'wx' }); co.

[`tools/setup.mjs`](https://github.com/quirq-ai/book/blob/main/tools/setup.mjs) · code · 1021 bytes

_Generated 2026-12-09 19:31 UTC from `main`._

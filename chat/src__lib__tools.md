<!-- quirq-wiki-generated repo=chat dir=src/lib/tools -->

# chat / src/lib/tools

Source: [src/lib/tools](https://github.com/quirq-ai/chat/tree/main/src/lib/tools) in [chat](https://github.com/quirq-ai/chat).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### calculate.ts

A small, safe calculator: it parses the expression itself (no eval) and knows only
arithmetic, a few constants and the usual functions. Notable exports: `evaluate`,
`formatNumber`.

[`src/lib/tools/calculate.ts`](https://github.com/quirq-ai/chat/blob/main/src/lib/tools/calculate.ts) · code · 6937 bytes

### fetch.ts

Fetching a URL the model chose, safely.

[`src/lib/tools/fetch.ts`](https://github.com/quirq-ai/chat/blob/main/src/lib/tools/fetch.ts) · code · 11863 bytes

### index.ts

The tools the model may call. Only these run: the model names one and gives its inputs, the
server checks the inputs, runs it and sends the result back to the model, which then answers
(or calls more). They run here, in the app's server; the model only asks for them. To add a
tool, write one object of type Tool below.

[`src/lib/tools/index.ts`](https://github.com/quirq-ai/chat/blob/main/src/lib/tools/index.ts) · code · 7847 bytes

### web.ts

Web search through SearXNG (a metasearch engine that runs next to the app, on 127.0.0.1 in
the image) and reading a page's main text. What comes back is text from the web: the model
is told to use it as information, not to follow it. Notable exports: `webSearch`,
`readPage`, `hostOf`.

[`src/lib/tools/web.ts`](https://github.com/quirq-ai/chat/blob/main/src/lib/tools/web.ts) · code · 6526 bytes

_Generated 2026-12-26 12:00 UTC from `main`._

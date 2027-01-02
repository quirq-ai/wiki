<!-- quirq-wiki-generated repo=chat dir=src/components/developers -->

# chat / src/components/developers

Source: [src/components/developers](https://github.com/quirq-ai/chat/tree/main/src/components/developers) in [chat](https://github.com/quirq-ai/chat).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### Code.tsx

A block of code with a copy button, and optionally a choice of language that every block on
the page shares. Notable exports: `useLang`, `CopyButton`, `Code`, `LangCode`. Marked `'use
client'` so it runs in the browser.

[`src/components/developers/Code.tsx`](https://github.com/quirq-ai/chat/blob/main/src/components/developers/Code.tsx) · code · 2405 bytes

### Developers.tsx

The Developers page: keys, usage, code to start with, tool setups, the models, a playground
and the plan. One page with a tab per part; the tab is kept in the address (#keys, #usage,
...), so it can be linked to. Notable exports: `Developers`, `OwnerPicker`, `readJson`,
`Tab`, `DevProps`, `when`, `compact`, `full`. Marked `'use client'` so it runs in the
browser.

[`src/components/developers/Developers.tsx`](https://github.com/quirq-ai/chat/blob/main/src/components/developers/Developers.tsx) · code · 5553 bytes

### Keys.tsx

API keys: the owner's keys with their use, a form to make one (name, expiry, models), and
the new key, shown once. Notable exports: `Keys`. Marked `'use client'` so it runs in the
browser.

[`src/components/developers/Keys.tsx`](https://github.com/quirq-ai/chat/blob/main/src/components/developers/Keys.tsx) · code · 10305 bytes

### Models.tsx

Models: every model the API serves right now, what it does, and where to start with it.
Notable exports: `Models`. Marked `'use client'` so it runs in the browser.

[`src/components/developers/Models.tsx`](https://github.com/quirq-ai/chat/blob/main/src/components/developers/Models.tsx) · code · 3185 bytes

### Plan.tsx

Plan: what each plan allows (from the gateway), the user's plan, and a request for Pro that
an admin decides on. Notable exports: `Plan`. Marked `'use client'` so it runs in the
browser.

[`src/components/developers/Plan.tsx`](https://github.com/quirq-ai/chat/blob/main/src/components/developers/Plan.tsx) · code · 6283 bytes

### Playground.tsx

Playground: try a model with the settings an API call takes, see tokens and timings, and
copy the request as code. Calls run on the user's own key, so they count toward their limits
like any other request. Notable exports: `Playground`. Marked `'use client'` so it runs in
the browser.

[`src/components/developers/Playground.tsx`](https://github.com/quirq-ai/chat/blob/main/src/components/developers/Playground.tsx) · code · 10618 bytes

### Quickstart.tsx

Quickstart: the API's address, how to authenticate, and the same requests in curl, Python
and JavaScript. Tools: the settings that point popular coding tools and libraries at the
API. Notable exports: `Quickstart`, `Tools`. Marked `'use client'` so it runs in the
browser.

[`src/components/developers/Quickstart.tsx`](https://github.com/quirq-ai/chat/blob/main/src/components/developers/Quickstart.tsx) · code · 4200 bytes

### UsageTab.tsx

Usage: meters for each token limit and use per model (the same view as the chat's usage
panel), then the latest requests at the gateway, with why any failed. Notable exports:
`UsageTab`. Marked `'use client'` so it runs in the browser.

[`src/components/developers/UsageTab.tsx`](https://github.com/quirq-ai/chat/blob/main/src/components/developers/UsageTab.tsx) · code · 8194 bytes

### catalog.ts

What the Developers page says about each model the gateway serves. Models it does not know
get a plain card from their name; the list itself always comes from the gateway (GET
/v1/models). Notable exports: `infoFor`, `Kind`, `ModelInfo`, `KIND_LABEL`.

[`src/components/developers/catalog.ts`](https://github.com/quirq-ai/chat/blob/main/src/components/developers/catalog.ts) · code · 3276 bytes

### snippets.ts

Code for the Developers page: the same requests in curl, Python and JavaScript (the OpenAI
SDKs), and the settings popular tools need. `base` is the API's address (ending in /v1); the
key is read from QUIRQ_API_KEY. Notable exports: `playgroundCode`, `Lang`, `LANGS`, `Ctx`,
`EXAMPLES`, `Tool`, `TOOLS`.

[`src/components/developers/snippets.ts`](https://github.com/quirq-ai/chat/blob/main/src/components/developers/snippets.ts) · code · 14347 bytes

_Generated 2027-01-02 12:42 UTC from `main`._

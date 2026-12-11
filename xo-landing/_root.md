<!-- quirq-wiki-generated repo=xo-landing dir=. -->

# xo-landing / (repository root)

Source: [(repository root)](https://github.com/quirq-ai/xo-landing/tree/main) in [xo-landing](https://github.com/quirq-ai/xo-landing).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .env.example

Environment template `.env.example` (values omitted from the wiki). PostHog Configuration.
Keys: `NEXT_PUBLIC_POSTHOG_PROJECT_TOKEN`, `NEXT_PUBLIC_POSTHOG_HOST`. Copy to `.env`
locally; never commit real credentials.

[`.env.example`](https://github.com/quirq-ai/xo-landing/blob/main/.env.example) · code · 295 bytes

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 19 pattern(s)
including `__v0_runtime_loader.js`, `__v0_devtools.tsx`, `__v0_jsx-dev-runtime.ts`,
`.snowflake/`, `.v0-trash/`, `.vercel/`, `next.user-config.*`, `.env`, and 11 more.
Generated and secret files matching these patterns are not in the clone the wiki summarizes.

[`.gitignore`](https://github.com/quirq-ai/xo-landing/blob/main/.gitignore) · other · 377 bytes

### README.md

The project README (“Overview”). XO&nbsp;·&nbsp;Web.

[`README.md`](https://github.com/quirq-ai/xo-landing/blob/main/README.md) · code · 5966 bytes

### Screenshot 2026-07-06 at 1.26.07 PM.png

Binary PNG asset (352.7 KB). Left unsummarized; open the file in the source repository if
you need the actual bytes. Wiki pages do not copy images, fonts, archives, or other
generated blobs.

[`Screenshot 2026-07-06 at 1.26.07 PM.png`](https://github.com/quirq-ai/xo-landing/blob/main/Screenshot 2026-07-06 at 1.26.07 PM.png) · binary · 361129 bytes

### Screenshot 2026-07-06 at 1.27.06 PM.png

Binary PNG asset (211.7 KB). Left unsummarized; open the file in the source repository if
you need the actual bytes. Wiki pages do not copy images, fonts, archives, or other
generated blobs.

[`Screenshot 2026-07-06 at 1.27.06 PM.png`](https://github.com/quirq-ai/xo-landing/blob/main/Screenshot 2026-07-06 at 1.27.06 PM.png) · binary · 216767 bytes

### Screenshot 2026-07-06 at 1.27.47 PM.png

Binary PNG asset (407.3 KB). Left unsummarized; open the file in the source repository if
you need the actual bytes. Wiki pages do not copy images, fonts, archives, or other
generated blobs.

[`Screenshot 2026-07-06 at 1.27.47 PM.png`](https://github.com/quirq-ai/xo-landing/blob/main/Screenshot 2026-07-06 at 1.27.47 PM.png) · binary · 417066 bytes

### XO_BRANDING.md

Markdown page “XO Branding Guide”. This project stores XO brand assets under docs/brand/xo
(not in public/, so they are not served by the Next.js app). Copy assets into public/ when a
page needs to serve them, for example public/xo-logo.svg at /xo-logo.svg.

[`XO_BRANDING.md`](https://github.com/quirq-ai/xo-landing/blob/main/XO_BRANDING.md) · code · 4744 bytes

### components.json

JSON document `components.json` whose top-level keys are `$schema`, `style`, `rsc`, `tsx`,
`tailwind`, `aliases`, `iconLibrary`. Structured data consumed by the surrounding app or
tooling.

[`components.json`](https://github.com/quirq-ai/xo-landing/blob/main/components.json) · code · 427 bytes

### drizzle.config.ts

dotenv.config({ path: ".env.local" }) Provides a default export as the module's public
entry.

[`drizzle.config.ts`](https://github.com/quirq-ai/xo-landing/blob/main/drizzle.config.ts) · code · 281 bytes

### next-env.d.ts

/ <reference types="next" /> / <reference types="next/image-types/global" /> Wired into a
Next.js app (App Router or Next APIs).

[`next-env.d.ts`](https://github.com/quirq-ai/xo-landing/blob/main/next-env.d.ts) · code · 251 bytes

### next.config.mjs

import { fileURLToPath } from "node:url" import { dirname } from "node:path" Provides a
default export as the module's public entry.

[`next.config.mjs`](https://github.com/quirq-ai/xo-landing/blob/main/next.config.mjs) · code · 313 bytes

### package.json

npm package manifest for `my-v0-project` v0.1.0. Scripts: `dev`, `build`, `start`, `lint`,
`db:push`, `db:generate`, `db:migrate`, `db:studio`.

[`package.json`](https://github.com/quirq-ai/xo-landing/blob/main/package.json) · code · 2593 bytes

### pnpm-lock.yaml

Package-manager lockfile (pnpm-lock.yaml, 170.8 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`pnpm-lock.yaml`](https://github.com/quirq-ai/xo-landing/blob/main/pnpm-lock.yaml) · lockfile · 174875 bytes

### pnpm-workspace.yaml

YAML file `pnpm-workspace.yaml`. Top-level keys: `allowBuilds`.

[`pnpm-workspace.yaml`](https://github.com/quirq-ai/xo-landing/blob/main/pnpm-workspace.yaml) · code · 61 bytes

### postcss.config.mjs

@type {import('postcss-load-config').Config} Provides a default export as the module's
public entry.

[`postcss.config.mjs`](https://github.com/quirq-ai/xo-landing/blob/main/postcss.config.mjs) · code · 146 bytes

### tsconfig.json

TypeScript compiler configuration for this package or app (paths, JSX mode, and strictness).
Downstream `tsc` and bundlers read it to typecheck and emit.

[`tsconfig.json`](https://github.com/quirq-ai/xo-landing/blob/main/tsconfig.json) · code · 695 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

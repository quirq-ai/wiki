<!-- quirq-wiki-generated repo=chat dir=. -->

# chat / (repository root)

Source: [(repository root)](https://github.com/quirq-ai/chat/tree/main) in [chat](https://github.com/quirq-ai/chat).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .dockerignore

`.dockerignore` tells git or Docker which paths to omit. It currently lists 6 pattern(s)
including `.env*`, `.git`, `.next`, `data`, `e2e`, `node_modules`. Generated and secret
files matching these patterns are not in the clone the wiki summarizes.

[`.dockerignore`](https://github.com/quirq-ai/chat/blob/main/.dockerignore) · other · 39 bytes

### .env.example

Environment template `.env.example` (values omitted from the wiki). The Clerk application xo
signs in with (the same one the inference gateway checks keys against). Keys:
`NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY`, `INFERENCE_BASE_URL`,
`INFERENCE_MODEL`, `DATA_DIR`, `SECRETS_KEY`, `APP_URL`. Copy to `.env` locally; never
commit real credentials.

[`.env.example`](https://github.com/quirq-ai/chat/blob/main/.env.example) · code · 721 bytes

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 9 pattern(s)
including `node_modules/`, `.next/`, `out/`, `*.tsbuildinfo`, `next-env.d.ts`, `.env*`,
`!.env.example`, `data/`, and 1 more. Generated and secret files matching these patterns are
not in the clone the wiki summarizes.

[`.gitignore`](https://github.com/quirq-ai/chat/blob/main/.gitignore) · other · 92 bytes

### Dockerfile

Container build file `Dockerfile`. Base image `node:22-slim`. Exposes ports `3000`. Starts
with `["start"]`. Instructions used: `FROM`, `WORKDIR`, `COPY`, `RUN`, `ENV`, `EXPOSE`,
`CMD`.

[`Dockerfile`](https://github.com/quirq-ai/chat/blob/main/Dockerfile) · other · 2730 bytes

### LICENSE

License text (MIT License). Governs use, modification, and distribution of this repository.
Read the full file in the source tree before depending on the project in a product or
redistribution.

[`LICENSE`](https://github.com/quirq-ai/chat/blob/main/LICENSE) · other · 1062 bytes

### README.md

The project README (“quirq chat”). A small chat app for quirq inference, in xo-coworker's
look with quirq's logo: sign in with your xo account, chat with the models the gateway
serves, find your conversations on the left, and see how much of your plan you have used.

[`README.md`](https://github.com/quirq-ai/chat/blob/main/README.md) · code · 14350 bytes

### docker-start.sh

The disk Launchpad mounts at $DATA_DIR may belong to root: give it to the app's user, then
run as that user. SearXNG (the web_search tool's engine) runs next to the app on
127.0.0.1:8888, also as that user, and is started again if it stops. Set SEARXNG_URL to use
another SearXNG instead. Shebang `#!/bin/sh`. Fails fast (`set -e`).

[`docker-start.sh`](https://github.com/quirq-ai/chat/blob/main/docker-start.sh) · code · 1056 bytes

### next.config.ts

const nextConfig: NextConfig = { output: "standalone", poweredByHeader: false, The service
worker is checked for updates on every visit, so a new release reaches installed apps at
once. async headers() { return [ { source: "/sw.js", headers: [ { key: "Cache-Control",
value: "no-cache, no-store, must-revalidate" }, { key: "Content-Type", value: "application/j
Provides a default export as the module's public entry.

[`next.config.ts`](https://github.com/quirq-ai/chat/blob/main/next.config.ts) · code · 550 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 158.2 KB). It pins the exact dependency tree
for reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`package-lock.json`](https://github.com/quirq-ai/chat/blob/main/package-lock.json) · lockfile · 162001 bytes

### package.json

npm package manifest for `quirq-chat` v0.1.0. A simple chat app for the inference API: sign
in with xo, chat, conversations kept on the left. Scripts: `dev`, `build`, `start`,
`typecheck`, `e2e`.

[`package.json`](https://github.com/quirq-ai/chat/blob/main/package.json) · code · 944 bytes

### tsconfig.json

TypeScript compiler configuration for this package or app (paths, JSX mode, and strictness).
Downstream `tsc` and bundlers read it to typecheck and emit.

[`tsconfig.json`](https://github.com/quirq-ai/chat/blob/main/tsconfig.json) · code · 670 bytes

_Generated 2026-12-25 12:43 UTC from `main`._

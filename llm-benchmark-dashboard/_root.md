<!-- quirq-wiki-generated repo=llm-benchmark-dashboard dir=. -->

# llm-benchmark-dashboard / (repository root)

Source: [(repository root)](https://github.com/quirq-ai/llm-benchmark-dashboard/tree/main) in [llm-benchmark-dashboard](https://github.com/quirq-ai/llm-benchmark-dashboard).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 2 pattern(s)
including `node_modules/`, `dist/`. Generated and secret files matching these patterns are
not in the clone the wiki summarizes.

[`.gitignore`](https://github.com/quirq-ai/llm-benchmark-dashboard/blob/main/.gitignore) · other · 20 bytes

### LICENSE

License text (MIT License). Governs use, modification, and distribution of this repository.
Read the full file in the source tree before depending on the project in a product or
redistribution.

[`LICENSE`](https://github.com/quirq-ai/llm-benchmark-dashboard/blob/main/LICENSE) · other · 1062 bytes

### README.md

The project README (“bench”). bench by [quirq](https://quirq.ai): an LLM serving and quality
leaderboard.

[`README.md`](https://github.com/quirq-ai/llm-benchmark-dashboard/blob/main/README.md) · code · 8636 bytes

### build.mjs

Builds the static site into dist/ (relative paths only, so it works at any URL prefix). node
build.mjs build node build.mjs serve build, then serve dist/ on http://localhost:$PORT
(default 3000) Every folder in runs/ is one benchmark run: meta.json plus the summary CSVs
from analyze.py (users, context, longdocs, timeline). They are collected into
dist/data/runs.json, which the page loads, and copied to dist/runs/ for download.

[`build.mjs`](https://github.com/quirq-ai/llm-benchmark-dashboard/blob/main/build.mjs) · code · 10366 bytes

### package.json

npm package manifest for `llm-benchmark-dashboard` v1.0.0. Leaderboard of LLM serving
benchmark runs on one RTX PRO 6000, plus a voice-agent A100 machine: every run stored,
scored and shown. Scripts: `build`, `dev`, `test`.

[`package.json`](https://github.com/quirq-ai/llm-benchmark-dashboard/blob/main/package.json) · code · 401 bytes

### vercel.json

JSON document `vercel.json` whose top-level keys are `$schema`, `framework`,
`installCommand`, `buildCommand`, `outputDirectory`. Structured data consumed by the
surrounding app or tooling.

[`vercel.json`](https://github.com/quirq-ai/llm-benchmark-dashboard/blob/main/vercel.json) · code · 198 bytes

_Generated 2026-12-20 11:16 UTC from `main`._

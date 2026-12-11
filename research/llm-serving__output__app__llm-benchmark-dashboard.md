<!-- quirq-wiki-generated repo=research dir=llm-serving/output/app/llm-benchmark-dashboard -->

# research / llm-serving/output/app/llm-benchmark-dashboard

Source: [llm-serving/output/app/llm-benchmark-dashboard](https://github.com/quirq-ai/research/tree/main/llm-serving/output/app/llm-benchmark-dashboard) in [research](https://github.com/quirq-ai/research).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### README.md

The project README (“bench”). bench by quirq: a leaderboard of every benchmark run in this
topic. Each run is stored in runs/__/ (four summary CSVs and a meta.json) and scored against
the best run on the board; each model's MMLU-Pro result is stored in evals/__mmlu-pro__/.
The pages.

[`llm-serving/output/app/llm-benchmark-dashboard/README.md`](https://github.com/quirq-ai/research/blob/main/llm-serving/output/app/llm-benchmark-dashboard/README.md) · code · 2602 bytes

### build.mjs

Builds the static site into dist/ (relative paths only, so it works at any URL prefix). node
build.mjs build node build.mjs serve build, then serve dist/ on http://localhost:$PORT
(default 3000) Every folder in runs/ is one benchmark run: meta.json plus the summary CSVs
from analyze.py (users, context, longdocs, timeline). They are collected into
dist/data/runs.json, which the page loads, and copied to dist/runs/ for download.

[`llm-serving/output/app/llm-benchmark-dashboard/build.mjs`](https://github.com/quirq-ai/research/blob/main/llm-serving/output/app/llm-benchmark-dashboard/build.mjs) · code · 5633 bytes

### package.json

npm package manifest for `llm-benchmark-dashboard` v1.0.0. Leaderboard of LLM serving
benchmark runs on one RTX PRO 6000 with vLLM: stored runs, scoring and interactive charts.
Scripts: `build`, `dev`, `test`.

[`llm-serving/output/app/llm-benchmark-dashboard/package.json`](https://github.com/quirq-ai/research/blob/main/llm-serving/output/app/llm-benchmark-dashboard/package.json) · code · 386 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

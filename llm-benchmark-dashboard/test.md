<!-- quirq-wiki-generated repo=llm-benchmark-dashboard dir=test -->

# llm-benchmark-dashboard / test

Source: [test](https://github.com/quirq-ai/llm-benchmark-dashboard/tree/main/test) in [llm-benchmark-dashboard](https://github.com/quirq-ai/llm-benchmark-dashboard).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### scoring.test.mjs

const runs = loadRuns(); attach each model's latest quality eval, the way the page does
const evals = loadEvals(undefined, runs); for (const r of runs) { const e = evals.filter((x)
=> x.meta.model_id === r.meta.model.id).at(-1); r.quality = e ? e.meta : null; } const
balanced = PRESETS.find((p) => p.id === 'balanced') Automated test file.

[`test/scoring.test.mjs`](https://github.com/quirq-ai/llm-benchmark-dashboard/blob/main/test/scoring.test.mjs) · code · 4211 bytes

_Generated 2026-12-09 19:31 UTC from `main`._

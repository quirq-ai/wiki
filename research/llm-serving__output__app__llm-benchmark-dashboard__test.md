<!-- quirq-wiki-generated repo=research dir=llm-serving/output/app/llm-benchmark-dashboard/test -->

# research / llm-serving/output/app/llm-benchmark-dashboard/test

Source: [llm-serving/output/app/llm-benchmark-dashboard/test](https://github.com/quirq-ai/research/tree/main/llm-serving/output/app/llm-benchmark-dashboard/test) in [research](https://github.com/quirq-ai/research).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### scoring.test.mjs

const runs = loadRuns(); attach each model's latest quality eval, the way the page does
const evals = loadEvals(undefined, runs); for (const r of runs) { const e = evals.filter((x)
=> x.meta.model_id === r.meta.model.id).at(-1); r.quality = e ? e.meta : null; } const
balanced = PRESETS.find((p) => p.id === 'balanced') Automated test file.

[`llm-serving/output/app/llm-benchmark-dashboard/test/scoring.test.mjs`](https://github.com/quirq-ai/research/blob/main/llm-serving/output/app/llm-benchmark-dashboard/test/scoring.test.mjs) · code · 4211 bytes

_Generated 2026-12-08 17:18 UTC from `main`._

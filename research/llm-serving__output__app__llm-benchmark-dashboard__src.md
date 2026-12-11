<!-- quirq-wiki-generated repo=research dir=llm-serving/output/app/llm-benchmark-dashboard/src -->

# research / llm-serving/output/app/llm-benchmark-dashboard/src

Source: [llm-serving/output/app/llm-benchmark-dashboard/src](https://github.com/quirq-ai/research/tree/main/llm-serving/output/app/llm-benchmark-dashboard/src) in [research](https://github.com/quirq-ai/research).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### app.css

bench (quirq). Light and dark are both selected; model colours are the validated Leading
class selectors include `num`, `muted`, `small`, `tiny`, `wrap`, `top`, `brand`, `nav`, and
55 more. Defines or consumes CSS custom properties (design tokens).

[`llm-serving/output/app/llm-benchmark-dashboard/src/app.css`](https://github.com/quirq-ai/research/blob/main/llm-serving/output/app/llm-benchmark-dashboard/src/app.css) · code · 18668 bytes

### app.js

bench (quirq): every benchmark run, scored and ranked, with model, compare, runs and method
pages. Plain ES module + d3 (global). Routes live in the URL hash.

[`llm-serving/output/app/llm-benchmark-dashboard/src/app.js`](https://github.com/quirq-ai/research/blob/main/llm-serving/output/app/llm-benchmark-dashboard/src/app.js) · code · 77727 bytes

### index.html

HTML document `index.html` titled “bench by quirq: open models on one RTX PRO 6000”. bench
by quirq: open models on one RTX PRO 6000.

[`llm-serving/output/app/llm-benchmark-dashboard/src/index.html`](https://github.com/quirq-ai/research/blob/main/llm-serving/output/app/llm-benchmark-dashboard/src/index.html) · code · 4005 bytes

### scoring.js

Scoring for bench, the quirq serving leaderboard. Pure functions, no DOM: the page imports
this module, and `node --test` checks it. How a run is scored 1. Eight measured metrics,
each read straight from the run's summary CSVs. 2.

[`llm-serving/output/app/llm-benchmark-dashboard/src/scoring.js`](https://github.com/quirq-ai/research/blob/main/llm-serving/output/app/llm-benchmark-dashboard/src/scoring.js) · code · 10703 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

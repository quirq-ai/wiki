<!-- quirq-wiki-generated repo=llm-benchmark-dashboard dir=src -->

# llm-benchmark-dashboard / src

Source: [src](https://github.com/quirq-ai/llm-benchmark-dashboard/tree/main/src) in [llm-benchmark-dashboard](https://github.com/quirq-ai/llm-benchmark-dashboard).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### app.css

bench (quirq). Light and dark are both selected; model colours are the validated Leading
class selectors include `num`, `muted`, `small`, `tiny`, `wrap`, `top`, `brand`, `nav`, and
59 more. Defines or consumes CSS custom properties (design tokens).

[`src/app.css`](https://github.com/quirq-ai/llm-benchmark-dashboard/blob/main/src/app.css) · code · 20589 bytes

### app.js

bench (quirq): every benchmark run, scored and ranked, with model, compare, runs and method
pages. Plain ES module + d3 (global). Routes live in the URL hash.

[`src/app.js`](https://github.com/quirq-ai/llm-benchmark-dashboard/blob/main/src/app.js) · code · 112574 bytes

### index.html

HTML document `index.html` titled “bench by quirq: open models on an RTX PRO 6000 and a
voice A100”. bench by quirq: open models on an RTX PRO 6000 and a voice A100.

[`src/index.html`](https://github.com/quirq-ai/llm-benchmark-dashboard/blob/main/src/index.html) · code · 4358 bytes

### scoring.js

Scoring for bench, the quirq serving leaderboard. Pure functions, no DOM: the page imports
this module, and `node --test` checks it. How a run is scored 1. Eight measured metrics,
each read straight from the run's summary CSVs. 2.

[`src/scoring.js`](https://github.com/quirq-ai/llm-benchmark-dashboard/blob/main/src/scoring.js) · code · 10703 bytes

_Generated 2026-12-19 11:07 UTC from `main`._

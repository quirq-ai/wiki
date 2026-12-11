<!-- quirq-wiki-generated repo=xo-landing dir=components/whitepaper -->

# xo-landing / components/whitepaper

Source: [components/whitepaper](https://github.com/quirq-ai/xo-landing/tree/main/components/whitepaper) in [xo-landing](https://github.com/quirq-ai/xo-landing).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### ai-referee.tsx

/* ──────────────────────────────────────────────────────────────── The AI referee. Notable
exports: `AiReferee`. Marked `'use client'` so it runs in the browser.

[`components/whitepaper/ai-referee.tsx`](https://github.com/quirq-ai/xo-landing/blob/main/components/whitepaper/ai-referee.tsx) · code · 26527 bytes

### paper-views.tsx

/* ──────────────────────────────────────────────────────────────── One paper, two readers.
Notable exports: `PaperViews`. Marked `'use client'` so it runs in the browser.

[`components/whitepaper/paper-views.tsx`](https://github.com/quirq-ai/xo-landing/blob/main/components/whitepaper/paper-views.tsx) · code · 7471 bytes

### quirq-calculator.tsx

/* ──────────────────────────────────────────────────────────────── The quirq calculator.
Notable exports: `QuirqCalculator`. Marked `'use client'` so it runs in the browser.

[`components/whitepaper/quirq-calculator.tsx`](https://github.com/quirq-ai/xo-landing/blob/main/components/whitepaper/quirq-calculator.tsx) · code · 23864 bytes

### quirq-field.tsx

/* The quirq field: particles drift up as dim work-in-progress, flash at the moment of
verification, and float on as minted quirqs. Some carry fragments of the paper's own
arithmetic. */ Notable exports: `QuirqField`. Marked `'use client'` so it runs in the
browser.

[`components/whitepaper/quirq-field.tsx`](https://github.com/quirq-ai/xo-landing/blob/main/components/whitepaper/quirq-field.tsx) · code · 3560 bytes

### quirq-visualization.tsx

/* ──────────────────────────────────────────────────────────────── The quirq calculator
page. Notable exports: `QuirqVisualization`. Wired into a Next.js app (App Router or Next
APIs). Marked `'use client'` so it runs in the browser.

[`components/whitepaper/quirq-visualization.tsx`](https://github.com/quirq-ai/xo-landing/blob/main/components/whitepaper/quirq-visualization.tsx) · code · 5116 bytes

### savings-lab.tsx

/* The savings lab: play with the paper's calculus. Notable exports: `SavingsLab`. Marked
`'use client'` so it runs in the browser.

[`components/whitepaper/savings-lab.tsx`](https://github.com/quirq-ai/xo-landing/blob/main/components/whitepaper/savings-lab.tsx) · code · 8691 bytes

### spacetime-scene.tsx

/* ──────────────────────────────────────────────────────────────── Spend bends the space.
Value climbs out. Notable exports: `SpacetimeScene`, `DOLLARS_PER_DEPTH`,
`QUIRQS_PER_HEIGHT`. Marked `'use client'` so it runs in the browser.

[`components/whitepaper/spacetime-scene.tsx`](https://github.com/quirq-ai/xo-landing/blob/main/components/whitepaper/spacetime-scene.tsx) · code · 14856 bytes

### three-helpers.tsx

/* Shared three.js helpers for the whitepaper visualizations: seeded rng, canvas-texture
text sprites (no drei), and the hand-rolled damped orbit rig. */ Notable exports:
`mulberry32`, `TextSprite`, `OrbitRig`, `OrbitApi`. Marked `'use client'` so it runs in the
browser.

[`components/whitepaper/three-helpers.tsx`](https://github.com/quirq-ai/xo-landing/blob/main/components/whitepaper/three-helpers.tsx) · code · 4477 bytes

### token-network.tsx

/* ──────────────────────────────────────────────────────────────── The paper as a galaxy,
in true 3D. Notable exports: `TokenNetwork`. Wired into a Next.js app (App Router or Next
APIs). Marked `'use client'` so it runs in the browser.

[`components/whitepaper/token-network.tsx`](https://github.com/quirq-ai/xo-landing/blob/main/components/whitepaper/token-network.tsx) · code · 39280 bytes

### validate-tabs.tsx

/* Two referees for the paper: a model you already talk to (live today), and an autonomous
agent (on its way). */ Notable exports: `ValidateTabs`. Marked `'use client'` so it runs in
the browser.

[`components/whitepaper/validate-tabs.tsx`](https://github.com/quirq-ai/xo-landing/blob/main/components/whitepaper/validate-tabs.tsx) · code · 3200 bytes

### validation-lab.tsx

/* ──────────────────────────────────────────────────────────────── The validation lab.
Notable exports: `ValidationLab`. Marked `'use client'` so it runs in the browser.

[`components/whitepaper/validation-lab.tsx`](https://github.com/quirq-ai/xo-landing/blob/main/components/whitepaper/validation-lab.tsx) · code · 21413 bytes

### visualize-shell.tsx

/* The 3D instrument is heavy (three.js) and cannot render on the server, so it loads behind
a dynamic client boundary. */ const QuirqVisualization = dynamic( () => import("./quirq-
visualization").then((m) => m.QuirqVisualization), { ssr: false, loading: () => ( Notable
exports: `VisualizeShell`. Wired into a Next.js app (App Router or Next APIs). Marked `'use
client'` so it runs in the browser.

[`components/whitepaper/visualize-shell.tsx`](https://github.com/quirq-ai/xo-landing/blob/main/components/whitepaper/visualize-shell.tsx) · code · 638 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

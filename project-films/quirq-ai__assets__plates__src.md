<!-- quirq-wiki-generated repo=project-films dir=quirq-ai/assets/plates/src -->

# project-films / quirq-ai/assets/plates/src

Source: [quirq-ai/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/quirq-ai/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### cost.mjs

cost: ALL-IN COST. The whitepaper's worked ticket priced in full (lib/whitepaper.ts:121-127
in the clone): inference $0.077 (38,000 tokens at $2/M plus 4,000 at $0.25/M), compute
$0.001 (90 CPU-seconds at $0.04/hr), two CRM calls at $0.01, environment amortization $0.03,
no intervention, no storage named: C_total = $0.128. At B = $4.00 and V = 1, Q = 4.00 quirqs
and cost per quirq = 0.128 / 4.00 = 0.032. engine.test.mjs reproduces both numbers.

[`quirq-ai/assets/plates/src/cost.mjs`](https://github.com/quirq-ai/project-films/blob/main/quirq-ai/assets/plates/src/cost.mjs) · code · 4591 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`quirq-ai/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/quirq-ai/assets/plates/src/example.mjs) · code · 2455 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`quirq-ai/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/quirq-ai/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`quirq-ai/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/quirq-ai/assets/plates/src/lib.mjs) · code · 9082 bytes

### meters.mjs

meters: TWO METERS. After the whitepaper's Figure 1 (lib/whitepaper.ts:57-63 in the clone):
the token is the input meter, what the machine drew; the quirq is the output meter, what the
machine delivered. Tokens stream into an agent and the token gauge reads them; that half
engraves with the plate. The other half is keyed (K-out, the accent): verified work leaves
the agent and the quirq gauge reads it, drawn on the word "second".

[`quirq-ai/assets/plates/src/meters.mjs`](https://github.com/quirq-ai/project-films/blob/main/quirq-ai/assets/plates/src/meters.mjs) · code · 3992 bytes

### snapshot.mjs

snapshot: THE SNAPSHOT DECIDES. The scoring rule of the whitepaper's section 4.1
(lib/whitepaper.ts:116-119 in the clone) on its own worked ticket: S0 before the agent
starts and S1 the moment it reports done bracket the work; the definition of done is three
weighted checks read from S1 (status closed 0.5, reply sent 0.3, knowledge-base article
linked 0.2); the first two pass, so V = (0.5 + 0.3 + 0) / 1.0 = 0.8.

[`quirq-ai/assets/plates/src/snapshot.mjs`](https://github.com/quirq-ai/project-films/blob/main/quirq-ai/assets/plates/src/snapshot.mjs) · code · 4532 bytes

### stage.mjs

stage: ONE CONTINUOUS SHOT.

[`quirq-ai/assets/plates/src/stage.mjs`](https://github.com/quirq-ai/project-films/blob/main/quirq-ai/assets/plates/src/stage.mjs) · code · 3934 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

<!-- quirq-wiki-generated repo=project-films dir=trees/assets/plates/src -->

# project-films / trees/assets/plates/src

Source: [trees/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/trees/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### books.mjs

books: THE BOOKS. What the page books every step (index.html:661 to :665): for the carbon a
step fixes, gppStep, it counts CO₂ absorbed = gppStep / 12 · 44, O₂ released = gppStep / 12
· 32 (one O₂ out per CO₂ in, :661, :662) and water transpired = gppStep / WUE · (0.6 + 0.4 ·
stoma) kg, WUE 3 g C per kg (:509, :663), stoma = 0.25 + 0.75 · soil water (:608): 3.7 kg at
the default 75 %.

[`trees/assets/plates/src/books.mjs`](https://github.com/quirq-ai/project-films/blob/main/trees/assets/plates/src/books.mjs) · code · 3268 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`trees/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/trees/assets/plates/src/example.mjs) · code · 2455 bytes

### keyed.mjs

Keyed groups (after the book film's plates): parts of a plate that a scene reveals on a word
of its own, kept out of the five layers so k.drawPlate leaves them alone. Each group is
written as <g class="K K-<key> t-<tone>"> after the layers, its labels in a nested stroke-
less group; the scene draws its strokes with k.draw and fades its text in on the word. Tones
(main, det, con, acc) take their colour from the scene's CSS.

[`trees/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/trees/assets/plates/src/keyed.mjs) · code · 1293 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`trees/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/trees/assets/plates/src/lib.mjs) · code · 9082 bytes

### rate.mjs

rate: THE RATE. The leaf's gross rate in the page's own model (index.html:586 to :594,
constants :505 to :513): A = P(I) · f(CO₂) · f(T) · w, in µmol of CO₂ per m² of leaf per
second. P(I) is a non-rectangular hyperbola in light (α 0.05, θ 0.7, P_max 14) that levels
off; f(CO₂) = ppm / (ppm + 280); f(T) a bell at 27 °C, σ 9; w = soil water / 0.75, at most
1.05 (:607).

[`trees/assets/plates/src/rate.mjs`](https://github.com/quirq-ai/project-films/blob/main/trees/assets/plates/src/rate.mjs) · code · 5040 bytes

### steps.mjs

steps: STEPPING THE YEARS. How the page moves time (index.html:687 to :703). Every frame it
advances the clock by speed × real time in steps of at most 0.02 day (about 29 min, :688).
The year buttons jump in coarser steps: +1 and +10 yr at 0.05 day (1.2 h), +100 yr at 0.12
day (2.9 h), +1000 yr at 0.3 day (7.2 h), so a thousand years is 365,000 / 0.3 = 1,216,667
steps (:701, :702).

[`trees/assets/plates/src/steps.mjs`](https://github.com/quirq-ai/project-films/blob/main/trees/assets/plates/src/steps.mjs) · code · 3775 bytes

### sugar.mjs

sugar: SUGAR TO WOOD. Where the fixed carbon goes, in the page's step (index.html:603 to
:665). All of it lands in the reserve, the starch store (:628). Breathing draws on it every
step, day and night: R = rm · living C · 2^((T - 20)/10), rm 9.0×10⁻⁹ per second (:508),
living C = leaf + 0.4 root + 0.06 wood + reserve (:623 to :627).

[`trees/assets/plates/src/sugar.mjs`](https://github.com/quirq-ai/project-films/blob/main/trees/assets/plates/src/sugar.mjs) · code · 4284 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

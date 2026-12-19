<!-- quirq-wiki-generated repo=project-films dir=harnesses/assets/plates/src -->

# project-films / harnesses/assets/plates/src

Source: [harnesses/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/harnesses/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### agents-geo.mjs

Where things stand on the plate "agents" (plate units; the wide mount). Notable exports:
`AGENTS`.

[`harnesses/assets/plates/src/agents-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/harnesses/assets/plates/src/agents-geo.mjs) · code · 185 bytes

### agents.mjs

One model behind ten agents: the ball stands on a shaft, and ten wires drop from the shaft
to ten windows (the scene draws the windows, so that they can move). Drawn for the wide
mount.

[`harnesses/assets/plates/src/agents.mjs`](https://github.com/quirq-ai/project-films/blob/main/harnesses/assets/plates/src/agents.mjs) · code · 1834 bytes

### balance-geo.mjs

Where things stand on the plate "balance", in screen pixels (mount ONE). Notable exports:
`BALANCE`.

[`harnesses/assets/plates/src/balance-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/harnesses/assets/plates/src/balance-geo.mjs) · code · 162 bytes

### balance.mjs

A pair of scales that cannot say which letter is better (frame 15): one page on the left
pan, eighteen on the right, and a dial with no hand. Drawn one to one (mount ONE). Keyed
parts: dial, hand (a dashed place where a hand would be), and the two piles as in "piles".

[`harnesses/assets/plates/src/balance.mjs`](https://github.com/quirq-ai/project-films/blob/main/harnesses/assets/plates/src/balance.mjs) · code · 2813 bytes

### gates-geo.mjs

The ten gates of frame 11, in screen pixels: five across, two down, alphabetical. In each
cell the model's slip comes from the right, the ring stands in the middle, and your file is
on the left. Frame 02 uses the same grid. Notable exports: `GRID`, `cell`, `GATE`.

[`harnesses/assets/plates/src/gates-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/harnesses/assets/plates/src/gates-geo.mjs) · code · 739 bytes

### gates.mjs

Ten gates: the opening in the ring, once for each harness (frame 11). Drawn one to one
(mount ONE). Keyed parts for cell i: f<i> your file, l<i> the line in it, w<i> the ring,
b<i> the bar, g<i> the slip.

[`harnesses/assets/plates/src/gates.mjs`](https://github.com/quirq-ai/project-films/blob/main/harnesses/assets/plates/src/gates.mjs) · code · 2266 bytes

### inside-geo.mjs

Where things stand on the plate "inside" (plate units; the mount PL: 240 + 0.9x, 114 +
0.9y). Notable exports: `INSIDE`.

[`harnesses/assets/plates/src/inside-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/harnesses/assets/plates/src/inside-geo.mjs) · code · 315 bytes

### inside.mjs

The instrument again, from close up, at its left side: your folder outside, the ring as a
wall with its slot and its gate, and the model at the far right. Between the wall and the
ball is the only place where anything happens: the letter goes one way, the answer comes
back. Drawn for the mount PL. Keyed parts: wall, walld, slot, gate, folder, sheet, sight.

[`harnesses/assets/plates/src/inside.mjs`](https://github.com/quirq-ai/project-films/blob/main/harnesses/assets/plates/src/inside.mjs) · code · 3914 bytes

### instrument-geo.mjs

Where things stand on the plate "instrument" (plate units; its centre is (800, 500)).
Notable exports: `INSTRUMENT`.

[`harnesses/assets/plates/src/instrument-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/harnesses/assets/plates/src/instrument-geo.mjs) · code · 162 bytes

### instrument.mjs

The instrument: a model held by its harness. The ball is the model. The ring is the harness,
and it has three ports, which are the film's three chapters: a slot (the letters that go
in), a gate (what the model asks for, let through or not) and a dial (what it all adds up
to). Keyed parts: ring, slot, gate, dial. Centre (800, 500).

[`harnesses/assets/plates/src/instrument.mjs`](https://github.com/quirq-ai/project-films/blob/main/harnesses/assets/plates/src/instrument.mjs) · code · 2893 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`harnesses/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/harnesses/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`harnesses/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/harnesses/assets/plates/src/lib.mjs) · code · 9082 bytes

### model-geo.mjs

The film's one machine. The model is a sealed ball: no window, no hands. The harness is the
ring that holds it, and everything that goes in or comes out passes through the ring: a slot
for letters, a gate for what the model asks, a dial for what it all costs. Notable exports:
`ball`, `ring`, `on`, `arc`.

[`harnesses/assets/plates/src/model-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/harnesses/assets/plates/src/model-geo.mjs) · code · 3439 bytes

### piles-geo.mjs

The ten piles of frames 06 and 14, in screen pixels: one column for each harness,
alphabetical, on one base line. A pile's height is its number of pages, to scale. Notable
exports: `PILES`, `colX`.

[`harnesses/assets/plates/src/piles-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/harnesses/assets/plates/src/piles-geo.mjs) · code · 315 bytes

### piles.mjs

The first letter of each of the ten harnesses, as a pile of pages, to scale (frame 06). One
page is 3,000 bytes. The letter lies on top of each pile, with its postmark, its folds and
its one blue line. Keyed parts for pile i: z<i> its face, p<i> the pages, from the table up;
t<i> the sheet on top; s<i> your sentence. Drawn one to one (mount ONE). Notable exports:
`pile`.

[`harnesses/assets/plates/src/piles.mjs`](https://github.com/quirq-ai/project-films/blob/main/harnesses/assets/plates/src/piles.mjs) · code · 3244 bytes

### totals.mjs

What the one-line edit cost in all, as piles of pages, to scale (frame 14): the same ten
columns as the plate "piles", at 7 pixels a page. Crush's is built from its three letters,
so that they can land one at a time; two columns have no clean total and stay empty. Keyed
parts: p<i>/t<i>/f<i>/s<i> as in "piles"; y, a, b, c, d<k> are the same parts of letter k in
column 3. Notable exports: `TOTALS`.

[`harnesses/assets/plates/src/totals.mjs`](https://github.com/quirq-ai/project-films/blob/main/harnesses/assets/plates/src/totals.mjs) · code · 1901 bytes

_Generated 2026-12-19 11:08 UTC from `main`._

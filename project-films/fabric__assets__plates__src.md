<!-- quirq-wiki-generated repo=project-films dir=fabric/assets/plates/src -->

# project-films / fabric/assets/plates/src

Source: [fabric/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/fabric/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### desk.mjs

The desk: where a company decides whether to sign. Each runs the same small program on its
own ledger and signs what comes out. Two plates share the parts: desk frame 06: the grower
and the roaster, the two programs alike, the two bills signed altered frame 18: the roaster
and the importer, both programs wired to say yes, one bill that gives the container away,
and the grower's own ledger taking it in.

[`fabric/assets/plates/src/desk.mjs`](https://github.com/quirq-ai/project-films/blob/main/fabric/assets/plates/src/desk.mjs) · code · 5865 bytes

### hard.mjs

Frame 20: the hard part. Who signs, who pays, who joins: a page waiting for names, a pile of
coins, and an empty chair, each over its own column.

[`fabric/assets/plates/src/hard.mjs`](https://github.com/quirq-ai/project-films/blob/main/fabric/assets/plates/src/hard.mjs) · code · 2792 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`fabric/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/fabric/assets/plates/src/keyed.mjs) · code · 1020 bytes

### ledgers.mjs

The three ledgers, taken out of their windows and opened side by side, each in the column
its house stands in. Two plates share them: copies frame 03: one line in each, and what
happens when the copies differ verdict frame 09: block 8 in each, two sales on two pages,
checked three times.

[`fabric/assets/plates/src/ledgers.mjs`](https://github.com/quirq-ai/project-films/blob/main/fabric/assets/plates/src/ledgers.mjs) · code · 5009 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`fabric/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/fabric/assets/plates/src/lib.mjs) · code · 9082 bytes

### order.mjs

Frame 08: the ordering service as a numbering machine. Signed bills go in at the left, the
machine gives them an order and nothing else, and one numbered block comes out three times.

[`fabric/assets/plates/src/order.mjs`](https://github.com/quirq-ai/project-films/blob/main/fabric/assets/plates/src/order.mjs) · code · 5083 bytes

### page.mjs

The ledger's first page, frames 16 and 17: the rule on the left, the member list on the
right. Frame 17 lays three requests on the left page and lets the list answer.

[`fabric/assets/plates/src/page.mjs`](https://github.com/quirq-ai/project-films/blob/main/fabric/assets/plates/src/page.mjs) · code · 3283 bytes

### parts.mjs

The parts every plate of this film is made of, so that a thing looks the same each time it
comes back: the three houses on the quay, the open ledger, container 7, the small program,
the three signatures, the bill of sale. Each part is drawn with a pen that has its own
origin, scale and turn, and returns its strokes by weight: { main, det, lbl, ... }.

[`fabric/assets/plates/src/parts.mjs`](https://github.com/quirq-ai/project-films/blob/main/fabric/assets/plates/src/parts.mjs) · code · 18511 bytes

### quay.mjs

The quay: the film's one drawing. Three houses stand side by side behind their fences, each
with a window wide enough for an open ledger, and container 7 stands on the stones in front
of whoever owns it.

[`fabric/assets/plates/src/quay.mjs`](https://github.com/quirq-ai/project-films/blob/main/fabric/assets/plates/src/quay.mjs) · code · 8791 bytes

### salt.mjs

Frame 14: a pinch of salt. Above, the price and its hash on the record; below, the
importer's guess, and they match. A cellar tips thirty-two digits over the price, the
record's hash becomes another one, and the right guess no longer matches it.

[`fabric/assets/plates/src/salt.mjs`](https://github.com/quirq-ai/project-films/blob/main/fabric/assets/plates/src/salt.mjs) · code · 3420 bytes

### twice.mjs

Frame 07: the same container, sold twice. Two bills leave container 7, one to the roaster
and one to the importer, and each carries the two signatures the rule asks for.

[`fabric/assets/plates/src/twice.mjs`](https://github.com/quirq-ai/project-films/blob/main/fabric/assets/plates/src/twice.mjs) · code · 2096 bytes

### watch.mjs

Frame 19: everything hangs on the rule, and the software is the quick part. At the left the
rule holds container 7 up; in the middle a stopwatch runs to the first transaction, 31
seconds after nothing (the article's own phases are marked around the dial, to scale).

[`fabric/assets/plates/src/watch.mjs`](https://github.com/quirq-ai/project-films/blob/main/fabric/assets/plates/src/watch.mjs) · code · 3802 bytes

_Generated 2026-12-24 12:53 UTC from `main`._

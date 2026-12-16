<!-- quirq-wiki-generated repo=project-films dir=harbor/assets/plates/src -->

# project-films / harbor/assets/plates/src

Source: [harbor/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/harbor/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### clock.mjs

Plate "clock": a file's age. Twelve hours on the dial, and the last two of them shaded: the
hand stands at now. The marks round the rim are files, each at the hour it was last touched.
Notable exports: `CLOCK`.

[`harbor/assets/plates/src/clock.mjs`](https://github.com/quirq-ai/project-films/blob/main/harbor/assets/plates/src/clock.mjs) · code · 1897 bytes

### harbour.mjs

Plate "harbour": a registry. An open shed on the same quay, with eight bays for a team's
images. An image is a parcel tied with string, the same parcel wherever it stands.

[`harbor/assets/plates/src/harbour.mjs`](https://github.com/quirq-ai/project-films/blob/main/harbor/assets/plates/src/harbour.mjs) · code · 2722 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`harbor/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/harbor/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lantern.mjs

Plate "lantern": the night round. A rail over the quay, and a lantern that hangs from it on
a runner. It is drawn over crate 1; a scene moves it along the rail from there. Notable
exports: `RAIL`.

[`harbor/assets/plates/src/lantern.mjs`](https://github.com/quirq-ai/project-films/blob/main/harbor/assets/plates/src/lantern.mjs) · code · 1685 bytes

### ledger.mjs

Plate "ledger": the database. The harbour master's ledger stands open on the quay, always in
the same place. One row for each file, one column for each project; what is written in it is
the scene's (src/scenes/_stage.mjs), because that is what changes.

[`harbor/assets/plates/src/ledger.mjs`](https://github.com/quirq-ai/project-films/blob/main/harbor/assets/plates/src/ledger.mjs) · code · 1586 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`harbor/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/harbor/assets/plates/src/lib.mjs) · code · 9082 bytes

### quay.mjs

Plate "quay": the disk. One stone quay across the whole frame, and on it the four files of
beacon, each a sealed crate. The crates are keyed (K-c1 to K-c4) so that a scene can bring
them ashore or take them away; nothing about a crate is ever redrawn.

[`harbor/assets/plates/src/quay.mjs`](https://github.com/quirq-ai/project-films/blob/main/harbor/assets/plates/src/quay.mjs) · code · 1301 bytes

### seal.mjs

Plate "seal": the seal of layer 1, close up. The same drawing as on the crate, with the 64
digits it is made from round its rim: one petal for every four of them. Notable exports:
`BIG`.

[`harbor/assets/plates/src/seal.mjs`](https://github.com/quirq-ai/project-films/blob/main/harbor/assets/plates/src/seal.mjs) · code · 1918 bytes

### ship.mjs

Plate "ship": a push. A small steamer lies alongside the quay, where the ledger will stand
later; its side goes down behind the quay's edge. Screen pixels, like the stage.

[`harbor/assets/plates/src/ship.mjs`](https://github.com/quirq-ai/project-films/blob/main/harbor/assets/plates/src/ship.mjs) · code · 3415 bytes

### stage-geo.mjs

The one stage of this film, in screen pixels: a quay with the four files of beacon at the
left, the harbour master's ledger at the right. Every frame from 04 to 21 takes its places
from here, so a crate or a row can never sit somewhere else in another frame. The plates are
mounted at 0,0 and full size: a plate's numbers are the screen's numbers. Names, digests and
sizes are read from the lab's output, never typed.

[`harbor/assets/plates/src/stage-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/harbor/assets/plates/src/stage-geo.mjs) · code · 8047 bytes

_Generated 2026-12-16 16:24 UTC from `main`._

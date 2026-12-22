<!-- quirq-wiki-generated repo=project-films dir=blink/assets/plates/src -->

# project-films / blink/assets/plates/src

Source: [blink/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/blink/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`blink/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/blink/assets/plates/src/example.mjs) · code · 2455 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`blink/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/blink/assets/plates/src/lib.mjs) · code · 9082 bytes

### shop-geo.mjs

The workshop: one long building, cut open, drawn once and used from frame 03 to frame 18.
World units: 1 unit is 1 px when the camera stands in a room. y 0 is the ceiling, y 640 the
floor. Every room is 1,160 wide and has the same case in the same place, so the card that
was clicked sits in one spot and only its state changes: text, look, box, list, dots.
Notable exports: `H`, `ROOM`, `X`, `CASE`, `IN`, `BRASS`, `HATCH`, `DOOR`, and 5 more.

[`blink/assets/plates/src/shop-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/blink/assets/plates/src/shop-geo.mjs) · code · 1814 bytes

### shop.mjs

shop: the workshop of shop-geo.mjs, as one plate for each room, the shell they stand in, the
roof (only drawn when the whole building is in view) and the glass that shuts a case. The
plates carry no text: Chrome paints SVG text at the size it had before a camera move, so the
letters on the drawers and the ruler's numbers are HTML in src/scenes/_shop.mjs. node
assets/plates/src/shop.mjs.

[`blink/assets/plates/src/shop.mjs`](https://github.com/quirq-ai/project-films/blob/main/blink/assets/plates/src/shop.mjs) · code · 18911 bytes

_Generated 2026-12-22 13:04 UTC from `main`._

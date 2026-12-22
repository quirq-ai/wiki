<!-- quirq-wiki-generated repo=project-films dir=platonic-representations/assets/plates/src -->

# project-films / platonic-representations/assets/plates/src

Source: [platonic-representations/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/platonic-representations/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### cave.mjs

Plate "cave" (frames 11 and 12): Plato's cave, cut open along its length. On the left the
end wall, turned a little to us, where the shadows fall; three people sitting with their
backs to the light; on the right the mouth, and outside it, in daylight, the thing itself.

[`platonic-representations/assets/plates/src/cave.mjs`](https://github.com/quirq-ai/project-films/blob/main/platonic-representations/assets/plates/src/cave.mjs) · code · 10700 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`platonic-representations/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/platonic-representations/assets/plates/src/example.mjs) · code · 2455 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`platonic-representations/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/platonic-representations/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`platonic-representations/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/platonic-representations/assets/plates/src/lib.mjs) · code · 9082 bytes

### machines.mjs

Plate "machines" (frame 01): two matching cabinets on either side of the thing. The one that
sees has a bellows and a lens and is turned to the violin itself; the one that reads has a
tray and two rollers for a word card. Their emblems, an eye and a book, head their lists
later on. machine() is also used by frame 02, where both print their rows of numbers.
Notable exports: `machine`, `place`, `M01`, `SEES_AT`, `READS_AT`.

[`platonic-representations/assets/plates/src/machines.mjs`](https://github.com/quirq-ai/project-films/blob/main/platonic-representations/assets/plates/src/machines.mjs) · code · 4612 bytes

### names.mjs

How long each of the 1,024 emoji names is, in letters, in code point order (lab/embed.swift
lists them; the first is "watch", the last "bearded person"). The wall of names draws each
name as a rule of its own length. Notable exports: `NAME_LENGTHS`.

[`platonic-representations/assets/plates/src/names.mjs`](https://github.com/quirq-ai/project-films/blob/main/platonic-representations/assets/plates/src/names.mjs) · code · 2979 bytes

### room.mjs

Plate "room" (frame 18): the photo that a caption has to describe. EXAMPLE. Every thing in
it is its own keyed group, so that a caption can light what it names and leave the rest
grey: chair (with the violin), cat, stand, clock, rug, window. The picture fills x 0 to 960,
y 60 to 830 of the sheet. Notable exports: `PHOTO`.

[`platonic-representations/assets/plates/src/room.mjs`](https://github.com/quirq-ai/project-films/blob/main/platonic-representations/assets/plates/src/room.mjs) · code · 6415 bytes

### things.mjs

The sixteen things the film's two lists hold, engraved for this film: our own line drawings
of the same kinds of object, not Apple's emoji (the model saw those; see FACTS.md).

[`platonic-representations/assets/plates/src/things.mjs`](https://github.com/quirq-ai/project-films/blob/main/platonic-representations/assets/plates/src/things.mjs) · code · 23131 bytes

### world.mjs

The film's recurring drawings, as geometry.

[`platonic-representations/assets/plates/src/world.mjs`](https://github.com/quirq-ai/project-films/blob/main/platonic-representations/assets/plates/src/world.mjs) · code · 13876 bytes

_Generated 2026-12-22 13:04 UTC from `main`._

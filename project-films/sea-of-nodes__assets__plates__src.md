<!-- quirq-wiki-generated repo=project-films dir=sea-of-nodes/assets/plates/src -->

# project-films / sea-of-nodes/assets/plates/src

Source: [sea-of-nodes/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/sea-of-nodes/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### berth.mjs

berth: THE SMALL SPACE. A berth in a timber quay, seen from above, and a barge that is too
long for it. One scale for both: the berth is as long as the biggest number 32 bits hold
(2,147,483,647), the barge as long as 50,000 x 50,000 (2,500,000,000). The barge is a keyed
group, so it can come in. Drawn in screen pixels. node assets/plates/src/berth.mjs.

[`sea-of-nodes/assets/plates/src/berth.mjs`](https://github.com/quirq-ai/project-films/blob/main/sea-of-nodes/assets/plates/src/berth.mjs) · code · 3020 bytes

### dial.mjs

dial: JAVA'S WHOLE NUMBERS, as an instrument with one hand. 0 is at the top; to the right
the numbers grow, to the left they fall, and at the bottom the biggest (2,147,483,647) meets
the smallest (-2,147,483,648), so a hand that goes on simply wraps around. The scene adds
the hand and the numbers. Drawn in screen pixels. node assets/plates/src/dial.mjs.

[`sea-of-nodes/assets/plates/src/dial.mjs`](https://github.com/quirq-ai/project-films/blob/main/sea-of-nodes/assets/plates/src/dial.mjs) · code · 2220 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`sea-of-nodes/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/sea-of-nodes/assets/plates/src/example.mjs) · code · 2455 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`sea-of-nodes/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/sea-of-nodes/assets/plates/src/keyed.mjs) · code · 1020 bytes

### landing.mjs

landing: THE ORDER, WRITTEN LAST. A jetty that forks after the test: one arm for yes, one
for no. Its places are numbered and empty; the barrels come ashore to them. The stem has
room before the test too, where a step could stand and doesn't. Drawn in screen pixels
(parts.mjs). node assets/plates/src/landing.mjs.

[`sea-of-nodes/assets/plates/src/landing.mjs`](https://github.com/quirq-ai/project-films/blob/main/sea-of-nodes/assets/plates/src/landing.mjs) · code · 2972 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`sea-of-nodes/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/sea-of-nodes/assets/plates/src/lib.mjs) · code · 9082 bytes

### parts.mjs

The things this film is made of, in screen units (1920x1080). One staging for all of it: we
stand at the water's edge and look out to sea. A step of the program is a barrel seen end
on, so it is a circle wherever it is: on the quay (the list), in the sea (the graph) and on
the landing (the order written last). The mark on its head says which step it is, and only
the multiply is blue. A thin line means "needs"; a thick chain means "must wait".

[`sea-of-nodes/assets/plates/src/parts.mjs`](https://github.com/quirq-ai/project-films/blob/main/sea-of-nodes/assets/plates/src/parts.mjs) · code · 14689 bytes

### sea.mjs

sea: what is left when the list goes. Open water to the horizon, in engraved rows that grow
as they come nearer. The scenes float the barrels on it. Drawn in screen pixels (parts.mjs).
node assets/plates/src/sea.mjs.

[`sea-of-nodes/assets/plates/src/sea.mjs`](https://github.com/quirq-ai/project-films/blob/main/sea-of-nodes/assets/plates/src/sea.mjs) · code · 560 bytes

### sheet.mjs

sheet: THE PAPER. The first page of the 1995 paper, engraved, not copied: the title and the
names are real and the scene sets them in type; the text is ruled strokes, and the small
figure is our own four lines as circles, light arrows and thick ones. Drawn in screen
pixels. node assets/plates/src/sheet.mjs.

[`sea-of-nodes/assets/plates/src/sheet.mjs`](https://github.com/quirq-ai/project-films/blob/main/sea-of-nodes/assets/plates/src/sheet.mjs) · code · 2157 bytes

### wharf.mjs

wharf: THE LIST. A timber wharf with five numbered places in a row, seen from the water: the
steps of the typed program stand on it in the order they were typed. The boards under the
places wait empty; the scenes write the number, the name and the code on them. Drawn in
screen pixels (parts.mjs, STAGE). node assets/plates/src/wharf.mjs.

[`sea-of-nodes/assets/plates/src/wharf.mjs`](https://github.com/quirq-ai/project-films/blob/main/sea-of-nodes/assets/plates/src/wharf.mjs) · code · 4442 bytes

### wide.mjs

wide: a real sea of nodes. One function of Prettier (skipSpace) as V8 kept it just before an
order was chosen, traced on this Mac: 142 steps, 92 of them tied down by thick lines and 50
afloat on thin ones (lab/one-sea.json, written by lab/sea.py). The places are chosen here,
by letting the lines pull and the steps push until they settle; V8 keeps no places at all.
Thick lines that only repeat what others already say are left out.

[`sea-of-nodes/assets/plates/src/wide.mjs`](https://github.com/quirq-ai/project-films/blob/main/sea-of-nodes/assets/plates/src/wide.mjs) · code · 7242 bytes

_Generated 2026-12-20 11:20 UTC from `main`._

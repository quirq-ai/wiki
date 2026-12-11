<!-- quirq-wiki-generated repo=project-films dir=book/assets/plates/src -->

# project-films / book/assets/plates/src

Source: [book/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/book/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`book/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/book/assets/plates/src/example.mjs) · code · 2455 bytes

### fresh.mjs

fresh: THE PAUSE. A three-hour dial since the agent last published. Book offers times while
the last publish is at most staleMinutes old (150 by default, src/config.js:20,
src/booking.js:67-72); after that slots() returns nothing (src/booking.js:86). The dial
fills the plate's left half; the scene mounts the real paused page on the right.

[`book/assets/plates/src/fresh.mjs`](https://github.com/quirq-ai/project-films/blob/main/book/assets/plates/src/fresh.mjs) · code · 3363 bytes

### handshake.mjs

handshake: THE HANDSHAKE. Book's five steps (README:29-34) as a sequence plate: four
lifelines (visitor, Book, your agent, your calendar) and seven numbered messages. The
lifelines engrave first; each message is a keyed group (K-1 to K-7) the scene draws on the
word that names it. K-6, the confirmation, is the accent. node
assets/plates/src/handshake.mjs.

[`book/assets/plates/src/handshake.mjs`](https://github.com/quirq-ai/project-films/blob/main/book/assets/plates/src/handshake.mjs) · code · 4276 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`book/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/book/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`book/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/book/assets/plates/src/lib.mjs) · code · 9082 bytes

### slots.mjs

slots: OPEN SLOTS, WORKED OUT. One illustrative week under Book's example settings
(config/booking.example.json): weekly hours mon to fri 10:00 to 13:00 and 15:00 to 18:00, a
30 minute grid, a 15 minute buffer around busy times, 12 hours' notice (now is Monday
morning, so Monday is out), 21 days ahead. The open slots (the accent) are computed here
with the rule in src/slots.js:88-112, so the drawing is the rule applied, not a guess.

[`book/assets/plates/src/slots.mjs`](https://github.com/quirq-ai/project-films/blob/main/book/assets/plates/src/slots.mjs) · code · 6070 bytes

### small.mjs

small: THE WHOLE THING. One Node process (the six files in src/, README:147-156) inside one
Docker container (Dockerfile: node:22-alpine, port 3000, data at /app/data), writing two
JSON files (src/store.js:20-21) atomically: a temporary file, then a rename
(src/store.js:10-14). No dependencies, no build step (README:25, package.json). Keyed groups
land on the narrator's words; the rename arrow is the accent.

[`book/assets/plates/src/small.mjs`](https://github.com/quirq-ai/project-films/blob/main/book/assets/plates/src/small.mjs) · code · 4612 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

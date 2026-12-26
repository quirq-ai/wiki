<!-- quirq-wiki-generated repo=project-films dir=perplexity-space/assets/plates/src -->

# project-films / perplexity-space/assets/plates/src

Source: [perplexity-space/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/perplexity-space/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### box-geo.mjs

Where everything is, so that plates and scenes agree. The box is drawn in its own units (520
wide, 400 high, plus its feet); a plate places it with { x, y, s }; a scene mounts the plate
with { x, y, s } again (see src/scenes/_mount.mjs). Notable exports: `B`, `at`, `rectAt`,
`WORLD`, `GATE`, `NEAR`, `STORE`, `PAIR`, and 6 more.

[`perplexity-space/assets/plates/src/box-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/perplexity-space/assets/plates/src/box-geo.mjs) · code · 3851 bytes

### clocks.mjs

clocks: THE SAME HALF HOUR, TWICE. On the left the Mac's clock, on the right the clock
inside the small computer. The hands are drawn by the scene, because they move. Frame 15.
node assets/plates/src/clocks.mjs.

[`perplexity-space/assets/plates/src/clocks.mjs`](https://github.com/quirq-ai/project-films/blob/main/perplexity-space/assets/plates/src/clocks.mjs) · code · 1091 bytes

### empty.mjs

empty: THE SAME VIEW AS world, WITH THE SMALL COMPUTER STILL IN PARTS. The wall, the screen,
the system, the memory and the disk are keyed, because frame 06 draws each on its own word.
node assets/plates/src/empty.mjs.

[`perplexity-space/assets/plates/src/empty.mjs`](https://github.com/quirq-ai/project-films/blob/main/perplexity-space/assets/plates/src/empty.mjs) · code · 1104 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`perplexity-space/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/perplexity-space/assets/plates/src/example.mjs) · code · 2455 bytes

### fence.mjs

fence: A FENCE KEEPS THINGS APART ONLY ABOVE THE GROUND. Everything here stands on one
operating system, and a hole in it leads under the fence. Frame 03. node
assets/plates/src/fence.mjs.

[`perplexity-space/assets/plates/src/fence.mjs`](https://github.com/quirq-ai/project-films/blob/main/perplexity-space/assets/plates/src/fence.mjs) · code · 3496 bytes

### gate.mjs

gate: THE BOOTH FROM NEARER. The box on the left, the gateway outside its wall, the notice
of what is allowed, the web. Frames 08, 09 and 20. node assets/plates/src/gate.mjs.

[`perplexity-space/assets/plates/src/gate.mjs`](https://github.com/quirq-ai/project-films/blob/main/perplexity-space/assets/plates/src/gate.mjs) · code · 930 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`perplexity-space/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/perplexity-space/assets/plates/src/keyed.mjs) · code · 1020 bytes

### laptop.mjs

laptop: YOUR COMPUTER, CUT OPEN. Everything on it is a room, and no door is locked: what you
can reach, a program you start can reach too. Frame 02. The same three things stand on the
floor in 03. node assets/plates/src/laptop.mjs.

[`perplexity-space/assets/plates/src/laptop.mjs`](https://github.com/quirq-ai/project-films/blob/main/perplexity-space/assets/plates/src/laptop.mjs) · code · 3231 bytes

### last.mjs

last: THE SMALL COMPUTER IN THE MIDDLE, ABOVE THE CLOSING ROW. Frame 21. It is keyed,
because it goes. node assets/plates/src/last.mjs.

[`perplexity-space/assets/plates/src/last.mjs`](https://github.com/quirq-ai/project-films/blob/main/perplexity-space/assets/plates/src/last.mjs) · code · 773 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`perplexity-space/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/perplexity-space/assets/plates/src/lib.mjs) · code · 9082 bytes

### near.mjs

near: THE SMALL COMPUTER FROM CLOSE BY. Frames 10 and 18. node assets/plates/src/near.mjs.

[`perplexity-space/assets/plates/src/near.mjs`](https://github.com/quirq-ai/project-films/blob/main/perplexity-space/assets/plates/src/near.mjs) · code · 626 bytes

### pair.mjs

pair: TWO SMALL COMPUTERS, THE SAME IN EVERYTHING BUT THEIR MEMORY. Frame 14. node
assets/plates/src/pair.mjs.

[`perplexity-space/assets/plates/src/pair.mjs`](https://github.com/quirq-ai/project-films/blob/main/perplexity-space/assets/plates/src/pair.mjs) · code · 460 bytes

### parts.mjs

The things this film draws more than once. The small computer inside its wall is one drawing
from frame 04 to frame 21: every plate takes it from box(), at whatever size it needs.
Beside it: the gateway's booth, the website on its globe, the ground they all stand on.
Places are in box-geo.mjs, so that the scenes can point at them. Notable exports: `hatchIn`,
`masked`, `ground`, `box`, `nameplate`, `booth`, `arm`, `sign`, and 13 more.

[`perplexity-space/assets/plates/src/parts.mjs`](https://github.com/quirq-ai/project-films/blob/main/perplexity-space/assets/plates/src/parts.mjs) · code · 17059 bytes

### round.mjs

round: THE BOOTH, TWICE. On the left a few addresses are allowed, on the right none. The
tries are drawn by the scene. Frame 19. node assets/plates/src/round.mjs.

[`perplexity-space/assets/plates/src/round.mjs`](https://github.com/quirq-ai/project-films/blob/main/perplexity-space/assets/plates/src/round.mjs) · code · 1401 bytes

### server.mjs

server: ONE MACHINE OF STEEL, MANY COMPUTERS OF SOFTWARE. The small computer gets its wall
and its name here; from this frame on it is always the same drawing. Frame 04. node
assets/plates/src/server.mjs.

[`perplexity-space/assets/plates/src/server.mjs`](https://github.com/quirq-ai/project-films/blob/main/perplexity-space/assets/plates/src/server.mjs) · code · 2248 bytes

### store.mjs

store: WHAT A SLEEPING SANDBOX LEAVES. The same ground at night: the agent's board, the
place of the small computer, and a table for the two files. Frames 12, 13 and 16. node
assets/plates/src/store.mjs.

[`perplexity-space/assets/plates/src/store.mjs`](https://github.com/quirq-ai/project-films/blob/main/perplexity-space/assets/plates/src/store.mjs) · code · 2051 bytes

### world.mjs

world: THE SMALL COMPUTER, THE BOOTH OUTSIDE ITS WALL, AND THE WEB. The main view of the
film (frames 07 to 10 and 21). The booth and the web are keyed, because they arrive on their
words. node assets/plates/src/world.mjs.

[`perplexity-space/assets/plates/src/world.mjs`](https://github.com/quirq-ai/project-films/blob/main/perplexity-space/assets/plates/src/world.mjs) · code · 1133 bytes

_Generated 2026-12-26 12:01 UTC from `main`._

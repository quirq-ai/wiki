<!-- quirq-wiki-generated repo=project-films dir=lockstep/assets/plates/src -->

# project-films / lockstep/assets/plates/src

Source: [lockstep/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/lockstep/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### check.mjs

check: FINGERPRINTS, EVERY 30 TICKS. Every 30 ticks (scripts/net/proto.gd:36) each player
hashes its whole world state with MD5 (scripts/sim/sim.gd:493-525: every body's transform,
velocity and spin, plus lives, timers and the random state) and reports it to the server
(scripts/net/client.gd:306-312), which compares it with its own hash for that tick
(scripts/net/server.gd:236-249, 322-325).

[`lockstep/assets/plates/src/check.mjs`](https://github.com/quirq-ai/project-films/blob/main/lockstep/assets/plates/src/check.mjs) · code · 5170 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`lockstep/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/lockstep/assets/plates/src/example.mjs) · code · 2455 bytes

### frame.mjs

frame: ONE FRAME, 22 BYTES.

[`lockstep/assets/plates/src/frame.mjs`](https://github.com/quirq-ai/project-films/blob/main/lockstep/assets/plates/src/frame.mjs) · code · 7418 bytes

### glyphs.mjs

Glyphs shared by the Lockstep plates: byte cells, a player's machine, the server rack, the
arena in plan, a fingerprint whorl and a snapshot. Geometry of the arena comes from
scripts/sim/arena.gd in the served build (FACTS.md): a 32 m square floor (HALF 16), corner
pockets 4.2 m, four pillars of radius 1.1 at 7.5 m, four baffles 3.6 m long at 12 m on the
diagonals, and the centre ring (scripts/view/view.gd, radius 3.3 to 3.45).

[`lockstep/assets/plates/src/glyphs.mjs`](https://github.com/quirq-ai/project-films/blob/main/lockstep/assets/plates/src/glyphs.mjs) · code · 6273 bytes

### input.mjs

input: ONE INPUT, THREE BYTES. What a player sends for one tick
(scripts/sim/sim.gd:106-110): a buttons byte (DASH 1, BRAKE 2, HOP 4; sim.gd:24-26) and the
move direction as two signed bytes, -127 to 127, already turned from the camera's view into
the arena's own axes (scripts/view/controls.gd:40-54). Keys and a gamepad fill the same
actions (controls.gd:9-15).

[`lockstep/assets/plates/src/input.mjs`](https://github.com/quirq-ai/project-films/blob/main/lockstep/assets/plates/src/input.mjs) · code · 7429 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`lockstep/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/lockstep/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`lockstep/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/lockstep/assets/plates/src/lib.mjs) · code · 9082 bytes

### same.mjs

same: SAME FRAME, SAME WORLD. The server steps the frame through its own copy of the game
(scripts/net/server.gd:322-328) and so does every player (scripts/net/client.gd:289-321):
the same scripts/sim/sim.gd, with the physics engine set to Jolt Physics in the exported
project settings, at 60 ticks a second (sim.gd:20, scripts/net/proto.gd:37).

[`lockstep/assets/plates/src/same.mjs`](https://github.com/quirq-ai/project-films/blob/main/lockstep/assets/plates/src/same.mjs) · code · 4748 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

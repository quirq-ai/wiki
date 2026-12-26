<!-- quirq-wiki-generated repo=project-films dir=game-timers/assets/plates/src -->

# project-films / game-timers/assets/plates/src

Source: [game-timers/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/game-timers/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### cannon.mjs

Plate "cannon": a sundial that does ring. A round stone with the hours on it, a small
cannon, and a lens on two arms that throws the noon sun onto the fuse. Such dials were
popular in the 18th century (Royal Museums Greenwich has one); this one is drawn for the
film, after no single dial. Keyed groups: stone (the round base), hours, arms (with the
lens), gun, fuse, ray, smoke belongs to the stage.

[`game-timers/assets/plates/src/cannon.mjs`](https://github.com/quirq-ai/project-films/blob/main/game-timers/assets/plates/src/cannon.mjs) · code · 7255 bytes

### castle-geo.mjs

Our own castle, in screen pixels: the castle and tower plates are mounted at 0,0 and full
size, so a plate's numbers are the screen's numbers. Every frame takes its places from here.
Notable exports: `GROUND`, `GATE`, `BACK`, `WALL1`, `KEEP`, `WALL2`, `NEW`, `POLES`, and 7
more.

[`game-timers/assets/plates/src/castle-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/game-timers/assets/plates/src/castle-geo.mjs) · code · 2061 bytes

### castle.mjs

Plate "castle": the player's castle without the new tower. A gatehouse, a keep with a
sundial on its wall, one old tower behind the gate, walls, and the hill they stand on. Drawn
for this film. Keyed groups, back to front: ground, back, walls, gate, keep, dial. Fills are
classes, so the page colours them for day and night: wall, roof, stone, dark, cloth, earth.

[`game-timers/assets/plates/src/castle.mjs`](https://github.com/quirq-ai/project-films/blob/main/game-timers/assets/plates/src/castle.mjs) · code · 8317 bytes

### dial-art.mjs

The sundial, for both of its sizes: small on the keep, and large when the film goes up to
it. d = { x, y, R }: the foot of the rod, and the length of an hour line. Notable exports:
`hourLines`, `NAMES`, `rod`, `shadowArt`.

[`game-timers/assets/plates/src/dial-art.mjs`](https://github.com/quirq-ai/project-films/blob/main/game-timers/assets/plates/src/dial-art.mjs) · code · 2396 bytes

### dial.mjs

Plate "dial": the sundial on the keep's wall, close up. The stones around it, the stone
slab, the hours from six to six for a wall that faces south at 47 degrees north, and the
rod. Nothing on it moves: the shadow belongs to the stage, and so does the pin. Keyed
groups: stones (the wall), slab, hours, names (the numerals), rod.

[`game-timers/assets/plates/src/dial.mjs`](https://github.com/quirq-ai/project-films/blob/main/game-timers/assets/plates/src/dial.mjs) · code · 4562 bytes

### field.mjs

Plate "field": a small field of wheat behind a fence, twice: ripe, and gone to seed. Keyed
groups: soil, ripe (all the plants, standing), dry (the same plants, broken and bare),
fence. Around (0, 0) at the middle of its front edge, about 470 wide and 250 high.

[`game-timers/assets/plates/src/field.mjs`](https://github.com/quirq-ai/project-films/blob/main/game-timers/assets/plates/src/field.mjs) · code · 3226 bytes

### glass-art.mjs

The hourglass, once: dashed in frame 02 (what you imagine), solid in frames 07 and 12 (the
server that counts). Around (0, 0), 428 high. at(k) scales it. Notable exports: `glassArt`.

[`game-timers/assets/plates/src/glass-art.mjs`](https://github.com/quirq-ai/project-films/blob/main/game-timers/assets/plates/src/glass-art.mjs) · code · 3435 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`game-timers/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/game-timers/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`game-timers/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/game-timers/assets/plates/src/lib.mjs) · code · 9082 bytes

### mini-art.mjs

The castle again, small enough for a phone's screen or for a row of seven. Same parts in the
same order as the large one (gatehouse, old tower behind it, keep with its flag pole, the
new tower on the right), drawn with few, firm lines. Around (0, 0): the middle of its ground
line, 300 wide at k = 1. Notable exports: `miniCastle`.

[`game-timers/assets/plates/src/mini-art.mjs`](https://github.com/quirq-ai/project-films/blob/main/game-timers/assets/plates/src/mini-art.mjs) · code · 3118 bytes

### rock.mjs

Plate "rock": the castle's hill, cut open. The castle stands on it at 0.52 of its size (the
stage puts it there), and under the keep there is a cellar. What is in the cellar is the
stage's business. Keyed groups: hill (the line of the ground), strata, stones, cellar,
roots.

[`game-timers/assets/plates/src/rock.mjs`](https://github.com/quirq-ai/project-films/blob/main/game-timers/assets/plates/src/rock.mjs) · code · 4814 bytes

### server-geo.mjs

The game's computer, in screen pixels: the same box in the same place in frames 04, 07, 08
and 14. A rack: a unit of disks on top, a window in the middle, a unit with the lamp and the
power button below. Notable exports: `BODY`, `WIN`, `TOPU`, `LOWU`, `LAMP`, `BUTTON`,
`TABLE`, `rowY`, and 1 more.

[`game-timers/assets/plates/src/server-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/game-timers/assets/plates/src/server-geo.mjs) · code · 897 bytes

### server.mjs

Plate "server": the game's computer, a rack with one window. What stands in the window is
the stage's business: a table, an hourglass, or one number. Keyed groups: body, units
(disks, lamp, power button), frame (the window's frame, over what is inside).

[`game-timers/assets/plates/src/server.mjs`](https://github.com/quirq-ai/project-films/blob/main/game-timers/assets/plates/src/server.mjs) · code · 3101 bytes

### stone.mjs

How this film draws stone, roofs, wood and cloth. Plain functions that return path data or
SVG text, used by the castle, the tower, the dial and the cannon, so that all of them look
cut by the same hand. The viewer's eye is at EYE: level lines above it bend up in the
middle, below it down. Notable exports: `courses`, `roundCourses`, `shade`, `slant`,
`teeth`, `consoles`, `cone`, `grass`, and 8 more.

[`game-timers/assets/plates/src/stone.mjs`](https://github.com/quirq-ai/project-films/blob/main/game-timers/assets/plates/src/stone.mjs) · code · 7189 bytes

### tower.mjs

Plate "tower": the new tower, in the castle's own pixels. Keyed groups, so that a scene can
bring them in alone: poles-b (the poles behind), stump, poles (the scaffold in front, with
nobody on it), tools, hoist, stones (waiting on the ground), done (the finished tower) and
flag.

[`game-timers/assets/plates/src/tower.mjs`](https://github.com/quirq-ai/project-films/blob/main/game-timers/assets/plates/src/tower.mjs) · code · 8739 bytes

_Generated 2026-12-26 12:01 UTC from `main`._

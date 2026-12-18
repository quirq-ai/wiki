<!-- quirq-wiki-generated repo=project-films dir=jepa/assets/plates/src -->

# project-films / jepa/assets/plates/src

Source: [jepa/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/jepa/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### arm-geo.mjs

The robot arm, in parts that a scene poses: the base (its foot at 0,0), the upper arm and
the forearm (each along +x from its joint), the elbow over both, and the hand (hanging down
from the wrist). Lengths are in the arm's own units: L1, L2 and the drop from the wrist to
the fingertips. Notable exports: `armSvg`, `reach`, `armPosed`, `ARM`.

[`jepa/assets/plates/src/arm-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/jepa/assets/plates/src/arm-geo.mjs) · code · 4197 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`jepa/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/jepa/assets/plates/src/lib.mjs) · code · 9082 bytes

### machine-geo.mjs

The machine: a small bench instrument that looks at a picture through a lens and writes a
card of eight numbers. Drawn from the side, lens to the left, in a 400 by 320 box. The
helper is the same drawing, because it is the same machine. Notable exports: `machineSvg`.

[`jepa/assets/plates/src/machine-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/jepa/assets/plates/src/machine-geo.mjs) · code · 3821 bytes

### map-geo.mjs

The map: a round chart on which each description is one dot. Its rim is the edge of the
toy's world: descriptions there are scaled to one size (length 2.83, the root of 8), so on
any flat view of them no dot can lie further out. Drawn around (0, 0). Notable exports:
`chartSvg`, `RIM`.

[`jepa/assets/plates/src/map-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/jepa/assets/plates/src/map-geo.mjs) · code · 1819 bytes

### plates.mjs

The film's four engravings as plates of their own, 1600 by 1000, from the same geometry the
scenes draw with: the room with its card and its eight numbers, the machine, the map, and
the arm. node assets/plates/src/plates.mjs writes ../room.svg, machine.svg, map.svg and
arm.svg The scenes place the geometry themselves (src/scenes/_kit.mjs, _map.mjs, _bench-
arm.mjs), since the cup, the card and the arm have to move.

[`jepa/assets/plates/src/plates.mjs`](https://github.com/quirq-ai/project-films/blob/main/jepa/assets/plates/src/plates.mjs) · code · 4978 bytes

### room-geo.mjs

The film's one room, on the lab's own grid: 32 units a side, window in rows 2 to 14 and
columns 4 to 28, table from row 26, a cup 8 wide and 7 tall standing on it at one of 25
places (lab/toy.py). Every picture in the film is this room, so the engraved photo, the
toy's pixels and the real table share their places. Everything is given in units of u.

[`jepa/assets/plates/src/room-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/jepa/assets/plates/src/room-geo.mjs) · code · 7118 bytes

_Generated 2026-12-18 11:42 UTC from `main`._

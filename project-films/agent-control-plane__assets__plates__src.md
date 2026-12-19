<!-- quirq-wiki-generated repo=project-films dir=agent-control-plane/assets/plates/src -->

# project-films / agent-control-plane/assets/plates/src

Source: [agent-control-plane/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/agent-control-plane/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### agents-geo.mjs

The four agents side by side (frames 01 and 02), in screen pixels. Notable exports: `HERO`.

[`agent-control-plane/assets/plates/src/agents-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/agent-control-plane/assets/plates/src/agents-geo.mjs) · code · 230 bytes

### agents.mjs

agents: FOUR AGENTS. One speaking machine, four times, the same size and the same ink, in
the order the film always keeps: Claude Code, Codex, Hermes, OpenClaw. Only their mouths
differ: each has to be asked in its own way. node assets/plates/src/agents.mjs Names, eyes,
the cranks and the addresses belong to the scenes (src/scenes/_agents.mjs).

[`agent-control-plane/assets/plates/src/agents.mjs`](https://github.com/quirq-ai/project-films/blob/main/agent-control-plane/assets/plates/src/agents.mjs) · code · 992 bytes

### calc.mjs

calc: A CALCULATOR. bc, the one in the terminal that comes with the Mac, drawn as the adding
machine it never was, so that nobody takes it for an agent. Frame 13 shows it big; the same
figure stands small in the fifth room (house.mjs). node assets/plates/src/calc.mjs Keys:
calc, calcd (fine lines), crank.

[`agent-control-plane/assets/plates/src/calc.mjs`](https://github.com/quirq-ai/project-films/blob/main/agent-control-plane/assets/plates/src/calc.mjs) · code · 658 bytes

### core.mjs

core: THE CORE. A cabinet on a stand with 489 drawers, one for each Python file of XO
Space's core (v2.3.0, lab/count.py). 458 are small. 31 are large: they hold the 54 places
where the core needs something that differs from agent to agent. The boxes themselves are
drawn by the scenes (src/scenes/_core.mjs), because frame 03 fills them with names and frame
14 finds them empty.

[`agent-control-plane/assets/plates/src/core.mjs`](https://github.com/quirq-ai/project-films/blob/main/agent-control-plane/assets/plates/src/core.mjs) · code · 3147 bytes

### engrave.mjs

engrave: the drawing engine behind this film's plates. A drawing is a list of strokes and
faces, painted back to front in one oblique projection. A face hides whatever was drawn
before it, the way an engraver leaves out the lines behind a box, so nothing needs a fill
and every plate keeps the film's light and its draw-on. Plain Node, no dependencies,
deterministic.

[`agent-control-plane/assets/plates/src/engrave.mjs`](https://github.com/quirq-ai/project-films/blob/main/agent-control-plane/assets/plates/src/engrave.mjs) · code · 8394 bytes

### figures.mjs

The figures of this film, drawn with the engraving engine: an agent (one speaking machine,
the same for all four), a translator at a desk, and the calculator. Each takes a sheet, the
layer it draws into, a place and a scale. A face hides what was drawn before it. Notable
exports: `agent`, `translator`, `calculator`, `crank`, `rr`, `MOUTHS`, `A`, `C`.

[`agent-control-plane/assets/plates/src/figures.mjs`](https://github.com/quirq-ai/project-films/blob/main/agent-control-plane/assets/plates/src/figures.mjs) · code · 9779 bytes

### geo.mjs

The one map of this film, in screen pixels: every plate is mounted one to one at (0, 0), so
a plate, a scene and a moving slip all read the same numbers. On the left the core (a
cabinet of 489 drawers), in the middle the front of the house with its one door, on the
right the rooms behind it, one over another: Claude Code, Codex, Hermes, OpenClaw, and one
that is empty.

[`agent-control-plane/assets/plates/src/geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/agent-control-plane/assets/plates/src/geo.mjs) · code · 4393 bytes

### house.mjs

house: THE HOUSE WITH ONE DOOR, in two plates. "rooms" is the house cut open: five rooms,
one over another. In each of the first four a translator sits by the wall and its agent
stands at the other end. The fifth is empty until frame 13. "front" is the wall in front of
them, with the one door and a plate for each card. Both are in screen pixels, so the door
never moves.

[`agent-control-plane/assets/plates/src/house.mjs`](https://github.com/quirq-ai/project-films/blob/main/agent-control-plane/assets/plates/src/house.mjs) · code · 6103 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`agent-control-plane/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/agent-control-plane/assets/plates/src/lib.mjs) · code · 9082 bytes

_Generated 2026-12-19 11:08 UTC from `main`._

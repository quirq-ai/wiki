<!-- quirq-wiki-generated repo=project-films dir=cricket/assets/plates/src -->

# project-films / cricket/assets/plates/src

Source: [cricket/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/cricket/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### ball.mjs

ball: THE BALL IS A RIGID BODY. A RigidBody3D of radius 0.036 m and mass 0.16 kg with its
own integrator (pck:scripts/ball.gd:2, :10, :11, :43 to :44), stepped by Jolt 120 times a
second (pck:project.binary). Each step adds gravity, drag, a side force while it swings and
the Magnus force of its spin (ball.gd:77 to :85). Side view; the swing force points out of
the page.

[`cricket/assets/plates/src/ball.mjs`](https://github.com/quirq-ai/project-films/blob/main/cricket/assets/plates/src/ball.mjs) · code · 5433 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`cricket/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/cricket/assets/plates/src/example.mjs) · code · 2455 bytes

### field.mjs

field: FIELDERS ON A NAVMESH. From above: the rope, an ellipse 62 m by 68 m from the middle
(pck:scripts/geo.gd:20, :21, :34 to :35), the pitch to scale, and a navigation mesh baked at
load (ground.gd:595 to :621; live: "navmesh baked in 61 ms: 134 polygons"), drawn here as a
schematic grid.

[`cricket/assets/plates/src/field.mjs`](https://github.com/quirq-ai/project-films/blob/main/cricket/assets/plates/src/field.mjs) · code · 7511 bytes

### keyed.mjs

Keyed groups (after the book film's plates): parts of a plate that a scene reveals on a word
of its own, kept out of the five layers so k.drawPlate leaves them alone. Each group is
written as <g class="K K-<key> t-<tone>"> after the layers, its labels in a nested stroke-
less group; the scene draws its strokes with k.draw and fades its text in on the word. Tones
(main, det, con, acc) take their colour from the scene's CSS.

[`cricket/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/cricket/assets/plates/src/keyed.mjs) · code · 1293 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`cricket/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/cricket/assets/plates/src/lib.mjs) · code · 9082 bytes

### turn.mjs

turn: SWING, THEN TURN. From above, two of my own deliveries on 10 Dec 2026 as the live ball
tracker read them: an inswinger at 129 km/h that swung 1.9 deg in the air (pitched 3.8 m
out), and an off-spinner at 77 km/h that turned 5.4 deg off the pitch (pitched 3.9 m out).

[`cricket/assets/plates/src/turn.mjs`](https://github.com/quirq-ai/project-films/blob/main/cricket/assets/plates/src/turn.mjs) · code · 4627 bytes

### wicket.mjs

wicket: STUMPS AND BAILS ARE RIGID BODIES. Seen from the bowler: three stumps of 0.65 kg and
two bails of 0.012 kg, each a RigidBody3D (pck:scripts/wicket.gd:8, :9, :31 to :57), to
scale (stump 0.711 m tall, radius 0.018 m, wicket 0.2286 m wide, geo.gd:15 to :17), with a
3x detail of one bail moved 3 cm.

[`cricket/assets/plates/src/wicket.mjs`](https://github.com/quirq-ai/project-films/blob/main/cricket/assets/plates/src/wicket.mjs) · code · 4073 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

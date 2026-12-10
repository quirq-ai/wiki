<!-- quirq-wiki-generated repo=project-films dir=kurukshetra/assets/plates/src -->

# project-films / kurukshetra/assets/plates/src

Source: [kurukshetra/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/kurukshetra/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### arms.mjs

arms: TOWERS AND ASTRAS, to one scale (4.6 px a metre).

[`kurukshetra/assets/plates/src/arms.mjs`](https://github.com/quirq-ai/project-films/blob/main/kurukshetra/assets/plates/src/arms.mjs) · code · 5896 bytes

### crowd.mjs

crowd: ONE CROWD ON A TILED NAVMESH. The valley from above, north up (field-geo.mjs): the
seven ridges, the two gates, the keep. Construction: the navmesh's tile grid, 14.4 m tiles
(nav_world.gd:13 to :24, 48 cells of 0.3 m) over the navmesh bounds, 22 by 26 = 572 (live
console: "572 tiles x 1 threads, 1190 polys").

[`kurukshetra/assets/plates/src/crowd.mjs`](https://github.com/quirq-ai/project-films/blob/main/kurukshetra/assets/plates/src/crowd.mjs) · code · 7237 bytes

### days.mjs

days: SEVEN OF THE EIGHTEEN DAYS. The campaign as scripts/story.gd defines it (:18 to :158):
seven chapters, Days 1, 4, 10, 13, 14, 17 and 18, each two waves (one tick per 10 soldiers,
short for foot, taller for horse, tallest for elephants) and each with its own turn, in the
game's words (the `objective` lines :26, :44, :63, :83, :103, :125, :145) and its commander
(:72, :92, :112, :134, :154).

[`kurukshetra/assets/plates/src/days.mjs`](https://github.com/quirq-ai/project-films/blob/main/kurukshetra/assets/plates/src/days.mjs) · code · 5282 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`kurukshetra/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/kurukshetra/assets/plates/src/example.mjs) · code · 2455 bytes

### field-geo.mjs

The battlefield from above, for the map plates (crowd, flow).

[`kurukshetra/assets/plates/src/field-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/kurukshetra/assets/plates/src/field-geo.mjs) · code · 7076 bytes

### fights.mjs

fights: THE ARMY FIGHTS BACK. A hero from above, to scale (10 px a metre), with the rules of
scripts/skirmish.gd: every 0.25 s (:105) soldiers near each standing hero join the fight,
nearest first (:120 to :163): up to 12 with spears or lances (MELEE_PER_HERO, :18) from 12 m
on foot or 18 m on horse (:15, :16), and up to 7 archers within 30 m (:19, :20); they let go
past 24 m and 36 m (:17, :21).

[`kurukshetra/assets/plates/src/fights.mjs`](https://github.com/quirq-ai/project-films/blob/main/kurukshetra/assets/plates/src/fights.mjs) · code · 5497 bytes

### flow.mjs

flow: ONE SEARCH FROM THE CAMP.

[`kurukshetra/assets/plates/src/flow.mjs`](https://github.com/quirq-ai/project-films/blob/main/kurukshetra/assets/plates/src/flow.mjs) · code · 6941 bytes

### keyed.mjs

Keyed groups (after the book film's plates): parts of a plate that a scene reveals on a word
of its own, kept out of the five layers so k.drawPlate leaves them alone. Each group is
written as <g class="K K-<key> t-<tone>"> after the layers, its labels in a nested stroke-
less group; the scene draws its strokes with k.draw and fades its text in on the word. Tones
(main, det, con, acc) take their colour from the scene's CSS.

[`kurukshetra/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/kurukshetra/assets/plates/src/keyed.mjs) · code · 1293 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`kurukshetra/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/kurukshetra/assets/plates/src/lib.mjs) · code · 9082 bytes

_Generated 2026-12-10 21:30 UTC from `main`._

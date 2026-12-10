<!-- quirq-wiki-generated repo=project-films dir=openworld/assets/plates/src -->

# project-films / openworld/assets/plates/src

Source: [openworld/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/openworld/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### camp.mjs

camp: FIG. 6, the camp from above, north (-Z) up, everything where scripts/main.gd puts it:
the fire and its 9 stones (0.85 m), 5 tents 12 m out facing the fire, 4 crates, the player
18 m south, the truck 12 m east and 14 m south facing east (:54-55, :237-306). The six
villagers at their start places: Bram and Esme sit 2.4 m from the fire, the others start 7 m
out (:67-80).

[`openworld/assets/plates/src/camp.mjs`](https://github.com/quirq-ai/project-films/blob/main/openworld/assets/plates/src/camp.mjs) · code · 7937 bytes

### clock.mjs

clock: FIG. 4, the game's day as a 24-hour dial (scripts/day_night.gd). Noon at the top,
midnight at the bottom, time running clockwise; the horizontal diameter is the horizon. The
sun is up from 06:00 to 18:00 (elevation = sin((hour - 6) / 12 × π), :39-40); night, when
the crickets come out inland, is after 19:18 and before 05:48 (:30-31; ambience.gd:35-40).
One day takes 24 real minutes (:8, :26); the game starts at 16:30 (:7).

[`openworld/assets/plates/src/clock.mjs`](https://github.com/quirq-ai/project-films/blob/main/openworld/assets/plates/src/clock.mjs) · code · 3970 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`openworld/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/openworld/assets/plates/src/example.mjs) · code · 2455 bytes

### ground.mjs

ground: FIG. 3, a section through the island, south coast to north coast, through the camp
and the highest point (data/section.json, from the decoded heightmap and control map). The
profile is the real height every 2 m; heights drawn 1.39 times the horizontal scale. The
trees drawn on it are the real instances within 12 m of the line (57 of them). Keyed groups
(scene 06): sand, grass, rock, trees. node assets/plates/src/ground.mjs.

[`openworld/assets/plates/src/ground.mjs`](https://github.com/quirq-ai/project-films/blob/main/openworld/assets/plates/src/ground.mjs) · code · 6352 bytes

### island.mjs

island: FIG. 2, the island as the generator left it. Drawn from the committed heightmap
(world/terrain/*.res, decoded into data/island.json by decode/export.py): the coast (0 m),
contours every 20 m with 100 and 200 m heavier, sea-floor lines at -4, -10 and -18 m, the 8
by 8 grid of 256 m Terrain3D regions, and the 2,048 m world square. North (-Z) is up.

[`openworld/assets/plates/src/island.mjs`](https://github.com/quirq-ai/project-films/blob/main/openworld/assets/plates/src/island.mjs) · code · 7152 bytes

### keyed.mjs

Keyed groups (after the book film's plates): parts of a plate that a scene reveals on a word
of its own, kept out of the five layers so k.drawPlate leaves them alone. Each group is
written as <g class="K K-<key> t-<tone>"> after the layers, its labels in a nested stroke-
less group; the scene draws its strokes with k.draw and fades its text in on the word. Tones
(main, det, con, acc) take their colour from the scene's CSS.

[`openworld/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/openworld/assets/plates/src/keyed.mjs) · code · 1293 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`openworld/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/openworld/assets/plates/src/lib.mjs) · code · 9082 bytes

### truck.mjs

truck: FIG. 5, the truck as Jolt sees it. The side elevation is the Kenney mesh's own crease
edges (art/kenney/vehicle-truck-yellow.glb at the scene's 1.45 scale, data/truck.json); over
it, from scenes/vehicle.tscn: the two collision boxes (dashed), the centre of mass 0.15 m
up, wheels of 0.435 m on a 2.20 m wheelbase, the headlight cone (32°, 80 m).

[`openworld/assets/plates/src/truck.mjs`](https://github.com/quirq-ai/project-films/blob/main/openworld/assets/plates/src/truck.mjs) · code · 6596 bytes

_Generated 2026-12-10 21:30 UTC from `main`._

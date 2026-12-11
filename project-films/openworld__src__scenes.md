<!-- quirq-wiki-generated repo=project-films dir=openworld/src/scenes -->

# project-films / openworld/src/scenes

Source: [openworld/src/scenes](https://github.com/quirq-ai/project-films/tree/main/openworld/src/scenes) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### 01-a-column-of-light.mjs

01 · A column of light. The open: the portfolio screenshot (the game at the camp, 16:32,
facing north). On "light" a loupe lifts the summit out of it, 2.94 times: beacon 1's light
column on the 228 m summit (FACTS.md, "The real screen": the pillar at x 525 is beacon 1).
On "twelve" a ring finds the game's own count in its HUD, "Beacons 0 / 12". Provides a
default export as the module's public entry.

[`openworld/src/scenes/01-a-column-of-light.mjs`](https://github.com/quirq-ai/project-films/blob/main/openworld/src/scenes/01-a-column-of-light.mjs) · code · 3956 bytes

### 02-open-world.mjs

02 · Open World. The name and the promise. The portfolio screenshot again, smaller, on the
right; on "foot" a ring finds the player (the green hood), on "truck" an arc finds the truck
at the frame's right edge. On "Godot" the stack from README.md:4 settles under the pills.
Provides a default export as the module's public entry.

[`openworld/src/scenes/02-open-world.mjs`](https://github.com/quirq-ai/project-films/blob/main/openworld/src/scenes/02-open-world.mjs) · code · 5060 bytes

### 04-one-seed.mjs

04 · One seed. The island plate engraves itself from the committed heightmap (FIG. 2,
data/island.json): the coast and 20 m contours, then on their words the seed, the rolling
hills, the ridged mountains, the ragged coast, and on "two" the 2,048 m side and its 8 by 8
regions (tools/build_world.gd:11,13,106-123). The beacons wait for 05, on the same sheet.
Provides a default export as the module's public entry.

[`openworld/src/scenes/04-one-seed.mjs`](https://github.com/quirq-ai/project-films/blob/main/openworld/src/scenes/04-one-seed.mjs) · code · 1997 bytes

### 05-twelve-beacons.mjs

05 · Twelve beacons. The same sheet as 04 (a pan): 04's labels fade, the view moves in, and
the beacons arrive from world/world_info.json on their words. "Three": the three summit
beacons in the accent with their heights and the 425 m between the first two
(build_world.gd:172-184). "Nine": the other nine, and the camp they keep 160 m from.

[`openworld/src/scenes/05-twelve-beacons.mjs`](https://github.com/quirq-ai/project-films/blob/main/openworld/src/scenes/05-twelve-beacons.mjs) · code · 2759 bytes

### 06-ground-cover.mjs

06 · Ground cover. FIG. 3: a section through the island from the south coast to the north,
through the camp and the highest point, from the decoded heightmap and control map
(data/section.json); heights drawn 1.39 times the horizontal.

[`openworld/src/scenes/06-ground-cover.mjs`](https://github.com/quirq-ai/project-films/blob/main/openworld/src/scenes/06-ground-cover.mjs) · code · 3819 bytes

### 08-day-and-night.mjs

08 · Day and night (night chapter). FIG. 4, the game's clock as a 24 hour dial
(scripts/day_night.gd): the sun up from 06:00 to 18:00 (:39-40), the hand at the start time,
16:30 (:7). On "turns" the hand sweeps one whole day, the 24 real minutes of :8 (the sweep
is the diagram's, not a recording).

[`openworld/src/scenes/08-day-and-night.mjs`](https://github.com/quirq-ai/project-films/blob/main/openworld/src/scenes/08-day-and-night.mjs) · code · 2875 bytes

### 09-the-truck.mjs

09 · The truck (night). FIG. 5: the truck as Jolt sees it. The side elevation is the Kenney
mesh's own crease edges (art/kenney/vehicle-truck-yellow.glb at the scene's 1.45 scale);
over it scenes/vehicle.tscn's collision boxes, wheels and centre of mass, and the headlight
cone.

[`openworld/src/scenes/09-the-truck.mjs`](https://github.com/quirq-ai/project-films/blob/main/openworld/src/scenes/09-the-truck.mjs) · code · 1980 bytes

### 10-the-camp.mjs

10 · The camp (night). FIG. 6: the camp from above, north up, everything where
scripts/main.gd puts it (:54-55, :237-306): the fire and its stones, five tents, four
crates, the truck, the player's start.

[`openworld/src/scenes/10-the-camp.mjs`](https://github.com/quirq-ai/project-films/blob/main/openworld/src/scenes/10-the-camp.mjs) · code · 2071 bytes

### 11-one-command.mjs

11 · One command (night). FIG. 7: the setup script itself, typeset from setup.ps1 at the
pinned commit: lines 26 to 38 (the pinned release URLs and their SHA-256 hashes) and 53 to
57 (the check). The command is README.md:13 (and setup.ps1:13). On "pins" the three pinned
versions are marked, on "SHA-256" the three hashes and the Get-FileHash call, on "refuses"
the delete and the throw. Nothing is altered; the gap between 38 and 53 is marked.

[`openworld/src/scenes/11-one-command.mjs`](https://github.com/quirq-ai/project-films/blob/main/openworld/src/scenes/11-one-command.mjs) · code · 7290 bytes

### 12-close.mjs

12 · Close. Dawn returns over the open's screenshot, a ghost this time. "Find all twelve":
twelve beacon pins in a row; "five fireworks": five bursts over them, and the toast's own
words quoted from scripts/main.gd:181-184 (a diagram and a quote, not the game's UI).

[`openworld/src/scenes/12-close.mjs`](https://github.com/quirq-ai/project-films/blob/main/openworld/src/scenes/12-close.mjs) · code · 7209 bytes

### _kit.mjs

Shared by the Open World scenes (build time only; motion() stays self-contained). still(): a
crop of the one real screen in a mount. CROP is in the file's own pixels (openworld.jpg is
1000 x 563), M is the mount on screen (x, y, w; the height follows the crop). X and Y map
file pixels to screen pixels for callouts. The camera, if any, moves the inner .cam wrapper,
never the mount's clip. Notable exports: `still`, `SHOT`, `CALLOUT_CSS`, `KEYED_CSS`, `PL`.

[`openworld/src/scenes/_kit.mjs`](https://github.com/quirq-ai/project-films/blob/main/openworld/src/scenes/_kit.mjs) · code · 2476 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

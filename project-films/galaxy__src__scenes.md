<!-- quirq-wiki-generated repo=project-films dir=galaxy/src/scenes -->

# project-films / galaxy/src/scenes

Source: [galaxy/src/scenes](https://github.com/quirq-ai/project-films/tree/main/galaxy/src/scenes) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### 01-two-galaxies.mjs

01 · Two galaxies (the hook). The live Collision preset, recorded frame by frame from the
deployed app (10 Dec 2026) and played at 1.5x: two disks swing through each other and come
out trailing tidal tails. The callouts land on "past" (the two cores in their close pass)
and on "tails" (the tails, traced where they are in that frame). Provides a default export
as the module's public entry.

[`galaxy/src/scenes/01-two-galaxies.mjs`](https://github.com/quirq-ai/project-films/blob/main/galaxy/src/scenes/01-two-galaxies.mjs) · code · 3871 bytes

### 02-galaxy-sandbox.mjs

02 · Galaxy Sandbox. The name lands on "Galaxy", the promise under it, beside the live app
as it opens (the Trio, 10 Dec 2026, with its own hint and dock). Callouts on the words: the
hint on "hurl", the big blue spiral (2,400 stars round one core) on "spiral". Provides a
default export as the module's public entry.

[`galaxy/src/scenes/02-galaxy-sandbox.mjs`](https://github.com/quirq-ai/project-films/blob/main/galaxy/src/scenes/02-galaxy-sandbox.mjs) · code · 3839 bytes

### 04-throw.mjs

04 · Throw. A real throw on the live app (10 Dec 2026), recorded frame by frame at 1x: press
at page (740, 160) on "Drag", drag to (580, 290), let go on "go". The new galaxy appears at
the press point and flies along the drag (sim.ts:828 to :836), then bends round the blue
core. On "flies" a ring picks the new galaxy up and follows it.

[`galaxy/src/scenes/04-throw.mjs`](https://github.com/quirq-ai/project-films/blob/main/galaxy/src/scenes/04-throw.mjs) · code · 5527 bytes

### 05-presets.mjs

05 · Presets. Three of the app's presets as they load on the live site (10 Dec 2026):
Binary, Cluster and Solo, each rising on its word while the HUD shows its star count (3,800,
3,360, 4,500; the app's stats pill). On "sliders" the real dock rises (Solo selected);
speed, gravity and trails are ringed on their words with their ranges (App.tsx:344 to :346),
and on "trails" both the galaxy and the dock change to the 100% capture.

[`galaxy/src/scenes/05-presets.mjs`](https://github.com/quirq-ai/project-films/blob/main/galaxy/src/scenes/05-presets.mjs) · code · 4571 bytes

### 07-a-disk-in-balance.mjs

07 · A disk in balance (night). The disk plate engraves itself while the narrator names a
galaxy's parts: the disk and core first, the arms on "arms", the circular speed curve on
"fast", and the accent (one star's circle, its velocity and its point on the curve) on
"circle". Every number on the plate is in FACTS.md (sim.ts:192 to :209). Provides a default
export as the module's public entry.

[`galaxy/src/scenes/07-a-disk-in-balance.mjs`](https://github.com/quirq-ai/project-films/blob/main/galaxy/src/scenes/07-a-disk-in-balance.mjs) · code · 1854 bytes

### 08-only-the-cores.mjs

08 · Only the cores (night). The pull plate: the trio's three cores and a field of stars
draw first; on "cores" one star's three pulls land (the accent); on "never" the star to star
link is drawn and crossed out; on "fourteen" one square lights, 14,100 star and core pairs a
step; on "eleven" the grid of every star pair draws round it, 783 squares of it. Numbers:
sim.ts:226 to :230 and :508 to :531, arithmetic in FACTS.md.

[`galaxy/src/scenes/08-only-the-cores.mjs`](https://github.com/quirq-ai/project-films/blob/main/galaxy/src/scenes/08-only-the-cores.mjs) · code · 1933 bytes

### 09-small-steps.mjs

09 · Small steps (night). The step plate: the pull against distance draws first; on "finite"
the softened peak is marked (12 px); on "frame" the frame splits into four; on "four" the
stepped orbit draws, step by step; on "velocity" the accent kicks (each step's velocity
turned toward the core) and on "position" the moves. sim.ts:44, :524, :527 to :537. Provides
a default export as the module's public entry.

[`galaxy/src/scenes/09-small-steps.mjs`](https://github.com/quirq-ai/project-films/blob/main/galaxy/src/scenes/09-small-steps.mjs) · code · 1949 bytes

### 10-merge.mjs

10 · Merge (night). Left, the merge plate: two cores and their stars; the two tests land on
"close" and "slow" (sim.ts:492), the merge arrow and the merged core on "merge", momentum on
"momentum", and the stars that stay on "stays".

[`galaxy/src/scenes/10-merge.mjs`](https://github.com/quirq-ai/project-films/blob/main/galaxy/src/scenes/10-merge.mjs) · code · 4126 bytes

### 11-close.mjs

11 · Close (dawn). The callback: the opening collision returns in a small mount, live at
1.2x. The name draws its outline on "Galaxy" and fills; "throw · collide · merge" lands word
by word; the live address arrives on "gravity"; the maker's credit settles under it (Made by
QuirqAI, with the quirq mark) as the voice ends. Then stillness while the music resolves.
Provides a default export as the module's public entry.

[`galaxy/src/scenes/11-close.mjs`](https://github.com/quirq-ai/project-films/blob/main/galaxy/src/scenes/11-close.mjs) · code · 5214 bytes

### _kit.mjs

Shared by the galaxy scenes (build time only; motion() stays self-contained). still(): a
crop of a real capture in a mount. CROP is in the file's own pixels, M is the mount on
screen (x, y, w; the height follows the crop). X and Y map file pixels to screen pixels for
callouts. clip(): a real recorded clip in a mount.

[`galaxy/src/scenes/_kit.mjs`](https://github.com/quirq-ai/project-films/blob/main/galaxy/src/scenes/_kit.mjs) · code · 3518 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

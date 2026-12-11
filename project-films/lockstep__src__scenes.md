<!-- quirq-wiki-generated repo=project-films dir=lockstep/src/scenes -->

# project-films / lockstep/src/scenes

Source: [lockstep/src/scenes](https://github.com/quirq-ai/project-films/tree/main/lockstep/src/scenes) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### 01-inputs.mjs

01 · Inputs, not positions. The hook: a real kickoff on the live game (recorded 10 Dec 2026,
the web build, You against Bot Tide), cropped clear of the game's own HUD. The HUD TICK runs
with the clip (the game's tick readout went 66 to 610 over these nine seconds). On the
right, what crosses the network each tick: "inputs" lands on its word, "positions" arrives
on "not" and is struck through on "positions".

[`lockstep/src/scenes/01-inputs.mjs`](https://github.com/quirq-ai/project-films/blob/main/lockstep/src/scenes/01-inputs.mjs) · code · 3867 bytes

### 02-name.mjs

02 · Lockstep Arena. The kickoff from 01 holds on its last frame and sinks away; the name
(the page's own title) draws its outline on "Lockstep" and fills; under it, what the game is
made of (1 to 4 players, three drones: server.gd:61, offline.gd:34); the two halves of the
film arrive as tabs on "game" and "netcode" (they are chapters I and II); the engine line
comes from the served build (Godot 4.7.2, Jolt Physics in the project settings).

[`lockstep/src/scenes/02-name.mjs`](https://github.com/quirq-ai/project-films/blob/main/lockstep/src/scenes/02-name.mjs) · code · 4675 bytes

### 04-arena.mjs

04 · The arena. The live game from above (10 Dec 2026, tick 1968, round 1): You (orange)
against Bot Tide (blue). Numbered callouts land on the words and a list in the margin keeps
them: your ball on "ball", the two corner pockets on "corner" and "pocket" (yours orange,
Bot Tide's blue; arena.gd:14-16), a core on "core", and on "costs" the burst a goal leaves
in the pocket owner's colour (view.gd:340-348), one life gone (sim.gd:311-315).

[`lockstep/src/scenes/04-arena.mjs`](https://github.com/quirq-ai/project-films/blob/main/lockstep/src/scenes/04-arena.mjs) · code · 3627 bytes

### 05-drones.mjs

05 · Drones. A real stretch of round 1 on the live game (recorded 10 Dec 2026, ticks 1999 to
2415, the overview camera turning): two drones walk cores into Bot Tide's pocket and one
drops in (the blue burst, view.gd:340-348). The drones steer for the pocket of whoever has
the most lives (brain.gd:80-113).

[`lockstep/src/scenes/05-drones.mjs`](https://github.com/quirq-ai/project-films/blob/main/lockstep/src/scenes/05-drones.mjs) · code · 5205 bytes

### 06-round.mjs

06 · Round over. The live game at tick 2674 (10 Dec 2026): 45 seconds into a three-minute
round, a core drops into your pocket (the orange burst) and the round ends, so that was your
last life (sim.gd:325-341 ends a round early only when one player is left); the game's own
banner names the winner.

[`lockstep/src/scenes/06-round.mjs`](https://github.com/quirq-ai/project-films/blob/main/lockstep/src/scenes/06-round.mjs) · code · 3468 bytes

### 08-input.mjs

08 · Three bytes (night). The input plate: a player's whole say for one tick is a buttons
byte (DASH 1, BRAKE 2, HOP 4) and a direction in two signed bytes (sim.gd:24-26, 106-110).

[`lockstep/src/scenes/08-input.mjs`](https://github.com/quirq-ai/project-films/blob/main/lockstep/src/scenes/08-input.mjs) · code · 2105 bytes

### 09-frame.mjs

09 · One frame (night).

[`lockstep/src/scenes/09-frame.mjs`](https://github.com/quirq-ai/project-films/blob/main/lockstep/src/scenes/09-frame.mjs) · code · 2031 bytes

### 10-same.mjs

10 · Same world (night). The frame from 09 goes into three machines, the server one of them
(server.gd:322-328, client.gd:289-321), each stepping it through the same sim.gd with Jolt
Physics (the exported project settings) at 60 ticks a second (sim.gd:20). The arena in each
is drawn from arena.gd; the bodies on it are an example state, the same in all three.

[`lockstep/src/scenes/10-same.mjs`](https://github.com/quirq-ai/project-films/blob/main/lockstep/src/scenes/10-same.mjs) · code · 2340 bytes

### 11-check.mjs

11 · Fingerprints (night). Every 30 ticks each player hashes its whole world with MD5 and
reports it (client.gd:306-312, sim.gd:493-525); the server checks it against its own
(server.gd:236-249). The prints at t and t + 30 match on "fingerprint"; at t + 60 a core is
1 mm off (the client's test hook, client.gd:313-315) on "millimetre"; on "snapshot" the
server sends a snapshot that everyone loads, itself included (server.gd:339-361).

[`lockstep/src/scenes/11-check.mjs`](https://github.com/quirq-ai/project-films/blob/main/lockstep/src/scenes/11-check.mjs) · code · 1948 bytes

### 12-web.mjs

12 · On the web (night). The live web build (10 Dec 2026, tick 3131, round 2) runs offline:
the page starts the game with no arguments, so main.gd picks offline mode (index.html
GODOT_CONFIG args [], main.gd:41-51), You against Bot Tide (offline.gd:27-33).

[`lockstep/src/scenes/12-web.mjs`](https://github.com/quirq-ai/project-films/blob/main/lockstep/src/scenes/12-web.mjs) · code · 4005 bytes

### 13-close.mjs

13 · Close. Dawn returns, and FIG. 6 (one frame in, the same world out on every machine)
comes back as a faint engraving behind the name, labels off. The callback first: "inputs,
not positions", struck again on "positions"; the name draws its outline on "Lockstep" and
fills; the tagline lands on "same"; the live address settles under it as the line ends. No
maker credit: the served game names none. Then stillness while the music resolves.

[`lockstep/src/scenes/13-close.mjs`](https://github.com/quirq-ai/project-films/blob/main/lockstep/src/scenes/13-close.mjs) · code · 4460 bytes

### _mount.mjs

Shared by the lockstep scenes (build time only; motion() stays self-contained). mount(): a
crop of a real capture in a mount. CROP is in the capture's 1x pixels (1600 wide; the @2x
file is used for sharpness), M is the mount on screen (x, y, w; the height follows the
crop). X and Y map capture pixels to screen pixels for callouts. clip(): a real recorded
clip (1600 x 1000, 30 fps) in a mount, cropped the same way.

[`lockstep/src/scenes/_mount.mjs`](https://github.com/quirq-ai/project-films/blob/main/lockstep/src/scenes/_mount.mjs) · code · 5227 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

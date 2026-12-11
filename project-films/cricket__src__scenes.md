<!-- quirq-wiki-generated repo=project-films dir=cricket/src/scenes -->

# project-films / cricket/src/scenes

Source: [cricket/src/scenes](https://github.com/quirq-ai/project-films/tree/main/cricket/src/scenes) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### 01-stumps.mjs

01 · Stumps. The open: a bowled wicket from my own chase on 10 Dec 2026, as the game
replayed it by itself (ball 0.4 of the second match, bowled2-auto.mp4 5.2 to 9.8 s: End-on,
then the Stump cam at 0.3x; the last frame is held 2.4 s; cut as open.mp4). The delivery's
own numbers stack up in the margin from the console line; on "rigid" rings pick out a flown
stump and a bail in the held frame and lead to the label.

[`cricket/src/scenes/01-stumps.mjs`](https://github.com/quirq-ai/project-films/blob/main/cricket/src/scenes/01-stumps.mjs) · code · 3829 bytes

### 02-boundary-line-cricket.mjs

02 · Boundary Line Cricket. The name lands on "Boundary", the promise under it, beside the
live menu (menu@2x.png, 10 Dec 2026, cropped to its title, overs and three modes). On
"bowl", "bat" and "watch" the matching mode line is underlined: [1] Full match, bowl first
then chase; [2] Chase; [3] Watch the AI sides play (hud.gd:217 to :230). The menu's own
hyphens are product text inside the capture.

[`cricket/src/scenes/02-boundary-line-cricket.mjs`](https://github.com/quirq-ai/project-films/blob/main/cricket/src/scenes/02-boundary-line-cricket.mjs) · code · 3078 bytes

### 04-bowl.mjs

04 · Bowl. My own bowling view on 10 Dec 2026 (bowl-aim-inswing@2x.png, ball 0.1 of the full
match), whole frame. Callouts on the words: the yellow target spot on "target" (WASD steers
it), the chosen delivery at top right on "five" (keys 1 to 5, bowling.gd:7 to :9), and
"Space: bowl" in the help line on "Space" (hud.gd:360). The help line's own hyphens are
product text inside the capture. Provides a default export as the module's public entry.

[`cricket/src/scenes/04-bowl.mjs`](https://github.com/quirq-ai/project-films/blob/main/cricket/src/scenes/04-bowl.mjs) · code · 4151 bytes

### 05-bat.mjs

05 · Bat. My own innings on 10 Dec 2026 (chaseA1.mp4 0.6 to 4.65 s, then its last frame held
3.3 s; cut as bat.mp4): the run up, my Space press about 1.6 s in, the edge, "OUT! T.
Ashdown caught by L. Penhallow". A key cap lands on "Space" (Space plays, hud.gd:358; 0.22 s
to contact, batter.gd:14).

[`cricket/src/scenes/05-bat.mjs`](https://github.com/quirq-ai/project-films/blob/main/cricket/src/scenes/05-bat.mjs) · code · 5137 bytes

### 06-ball-tracker.mjs

06 · Ball tracker. The tracker for my inswinger, ball 0.1 of the full match, opened with T
between balls on 10 Dec 2026 (tr02c@2x.png, whole frame). On "tracker" a loupe lifts its
panel out large (Pitching Outside off, Impact Bat, Going on to Hitting, Delivery Inswinger
129 km/h, Swing 1.9 deg in; replay.gd:805 to :844).

[`cricket/src/scenes/06-ball-tracker.mjs`](https://github.com/quirq-ai/project-films/blob/main/cricket/src/scenes/06-ball-tracker.mjs) · code · 5644 bytes

### 07-replays.mjs

07 · Replays. The six off my outswinger on 10 Dec 2026, replayed by the game on its own
(ball05.mp4 8.2 to 14.7 s; cut as replay.mp4): Side-on as the shot is played, then the Ball
cam into the stand. On "Sixes" a ring picks out the game's own tag, "REPLAY · SIX · F.

[`cricket/src/scenes/07-replays.mjs`](https://github.com/quirq-ai/project-films/blob/main/cricket/src/scenes/07-replays.mjs) · code · 4234 bytes

### 09-a-rigid-ball.mjs

09 · A rigid ball (night). The ball plate engraves itself: a RigidBody3D of radius 0.036 m
and 0.16 kg on its own integrator (ball.gd:2 to :44), stepped by Jolt 120 times a second
(project.binary). The step ticks (accent) land on "120"; then each force on its word:
gravity 9.81, drag with Cd 0.42, the swing side force, the spin's Magnus force (ball.gd:12
to :18, :77 to :85). Every number is in FACTS.md.

[`cricket/src/scenes/09-a-rigid-ball.mjs`](https://github.com/quirq-ai/project-films/blob/main/cricket/src/scenes/09-a-rigid-ball.mjs) · code · 1973 bytes

### 10-swing-and-turn.mjs

10 · Swing and turn (night). Two of my deliveries from above, as the live tracker measured
them: the inswinger (129 km/h) bends 1.9 deg in the air and runs straight once it pitches,
because the side force stops at the first bounce (ball.gd:148 to :150); the off-spinner (77
km/h) flies straight and turns 5.4 deg off the pitch.

[`cricket/src/scenes/10-swing-and-turn.mjs`](https://github.com/quirq-ai/project-films/blob/main/cricket/src/scenes/10-swing-and-turn.mjs) · code · 2130 bytes

### 11-the-wicket.mjs

11 · The wicket (night). The wicket to scale, seen from the bowler: three stumps of 0.65 kg
and two bails of 0.012 kg, each its own RigidBody3D (wicket.gd:8, :9, :31 to :57). On
"shifts" a 3x detail moves one bail 3 cm; on "breaks" the rule (a bail moves more than 0.03
m or turns about 20 deg, or a stump leans about 10 deg, wicket.gd:124 to :135), and the
verdict. Provides a default export as the module's public entry.

[`cricket/src/scenes/11-the-wicket.mjs`](https://github.com/quirq-ai/project-films/blob/main/cricket/src/scenes/11-the-wicket.mjs) · code · 1946 bytes

### 12-fielders.mjs

12 · Fielders (night). The field from above: the rope (62 m by 68 m from the middle), the
pitch to scale, a schematic navmesh (baked at load, 134 polygons in 61 ms on the day).

[`cricket/src/scenes/12-fielders.mjs`](https://github.com/quirq-ai/project-films/blob/main/cricket/src/scenes/12-fielders.mjs) · code · 2149 bytes

### 13-close.mjs

13 · Close (paper). The callback: the open's Stump cam returns in a band mount
(bowled2-auto.mp4 from 6.25 s, cut as close.mp4, its last frame held), timed so the ball
reaches the stumps on "knocked".

[`cricket/src/scenes/13-close.mjs`](https://github.com/quirq-ai/project-films/blob/main/cricket/src/scenes/13-close.mjs) · code · 5069 bytes

### _kit.mjs

Shared by the galaxy scenes (build time only; motion() stays self-contained). still(): a
crop of a real capture in a mount. CROP is in the file's own pixels, M is the mount on
screen (x, y, w; the height follows the crop). X and Y map file pixels to screen pixels for
callouts. clip(): a real recorded clip in a mount.

[`cricket/src/scenes/_kit.mjs`](https://github.com/quirq-ai/project-films/blob/main/cricket/src/scenes/_kit.mjs) · code · 3518 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

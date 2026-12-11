<!-- quirq-wiki-generated repo=project-films dir=wildfire/src/scenes -->

# project-films / wildfire/src/scenes

Source: [wildfire/src/scenes](https://github.com/quirq-ai/project-films/tree/main/wildfire/src/scenes) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### 01-two-in-the-afternoon.mjs

01 · Two in the afternoon (the hook). The live default run, recorded frame by frame from the
deployed app (10 Dec 2026): from the 14:00 ignition to midnight, three minutes of the app's
own timeline per video frame, with its clock beside it (the header's em dash is cropped
out). Callouts: the ignition on "starts" (its time on "two"), the wind on "south-west wind",
the burning west flank on "edge", the clock's 00:00 on "midnight".

[`wildfire/src/scenes/01-two-in-the-afternoon.mjs`](https://github.com/quirq-ai/project-films/blob/main/wildfire/src/scenes/01-two-in-the-afternoon.mjs) · code · 4893 bytes

### 02-wildfire-spread.mjs

02 · Wildfire Spread (the name and the promise). The cut crosses from the hook's last frame
to the same frame as a still (hook frame 600, Day 2 00:00), which settles back into a ghost.
The name draws its outline on "Wildfire" and fills; the promise sets on "fire-behaviour"; on
"hour by hour" four real frames of the same run rise in a row, each with its clock and its
"Area burned" (16:00 332 ac, 18:00 671, 20:00 1,005, 00:00 2,248).

[`wildfire/src/scenes/02-wildfire-spread.mjs`](https://github.com/quirq-ai/project-films/blob/main/wildfire/src/scenes/02-wildfire-spread.mjs) · code · 4084 bytes

### 04-scrub.mjs

04 · Scrub. A real drag of the live app's timeline (10 Dec 2026), recorded frame by frame:
from Day 2 00:00 back to 14:00 (0 ac) and on to Day 2 14:00 (6,170 ac), with the app's clock
beside it. A ring rides the timeline thumb (its x from the capture's own minute, frame by
frame); the clock's time is boxed on "first spark"; on "faint line" the hourly perimeters
and their own legend entry are marked. The HUD follows "Area burned".

[`wildfire/src/scenes/04-scrub.mjs`](https://github.com/quirq-ai/project-films/blob/main/wildfire/src/scenes/04-scrub.mjs) · code · 4600 bytes

### 05-hot-spots.mjs

05 · Hot spots. The live run from 14:11 to 20:00 (10 Dec 2026), two minutes of the app's
timeline per video frame, beside the first row of its own hot spot list (H-01, "ENE flank
(head)", tracked 12 to 350 minutes over the clip).

[`wildfire/src/scenes/05-hot-spots.mjs`](https://github.com/quirq-ai/project-films/blob/main/wildfire/src/scenes/05-hot-spots.mjs) · code · 5515 bytes

### 06-spot-fire.mjs

06 · Spot fire. A real "Add ignition" click on the live app at 17:30 (10 Dec 2026), recorded
frame by frame: the hover readout on the Ridgeline lookout first says "Arrival Day 2 ·
05:12"; a spot fire dropped about 420 m south-west of it (frame 35) re-solves the run; back
on the lookout the readout says "Day 1 · 18:44", and the clock runs on to 19:00 as the
flames arrive.

[`wildfire/src/scenes/06-spot-fire.mjs`](https://github.com/quirq-ai/project-films/blob/main/wildfire/src/scenes/06-spot-fire.mjs) · code · 4308 bytes

### 07-containment-line.mjs

07 · Containment line. A real drag with the live app's "Containment line" tool at Day 2
00:00 (10 Dec 2026), recorded frame by frame: the line is drawn along the valley road
(frames 16 to 86), the model re-solves on release (frame 87), then the clock runs on to Day
2 14:00 and the fire stops at the line.

[`wildfire/src/scenes/07-containment-line.mjs`](https://github.com/quirq-ai/project-films/blob/main/wildfire/src/scenes/07-containment-line.mjs) · code · 2922 bytes

### 09-one-sweep.mjs

09 · One sweep (night). The sweep plate: the landscape the model solves and a magnified
patch around the ignition.

[`wildfire/src/scenes/09-one-sweep.mjs`](https://github.com/quirq-ai/project-films/blob/main/wildfire/src/scenes/09-one-sweep.mjs) · code · 2763 bytes

### 10-pace.mjs

10 · Pace (night). What one step of the sweep costs (src/fire.js:119-129): the formula on
"takes", what the speed is made of on "speed", then the four factors on their own words: the
fuel's base rate on "fuel's" (src/field.js:11-12), moisture on "damp" (src/fire.js:70-72),
wind on "wind" (src/fire.js:88-90, 120-121), slope on "slope" (src/fire.js:122-123). Values
at the default 8% moisture and 24 km/h south-west wind.

[`wildfire/src/scenes/10-pace.mjs`](https://github.com/quirq-ai/project-films/blob/main/wildfire/src/scenes/10-pace.mjs) · code · 2153 bytes

### 11-the-edge.mjs

11 · The edge (night). Left, the edge plate: the arrival minutes around the ignition with
the edge at 15:00, 16:00 and 18:00 drawn as the boundary of the cells reached by then, on
"edge", "minute" and "contour" (src/contour.js:1-5: the perimeter at minute t is the level
set arrival = t).

[`wildfire/src/scenes/11-the-edge.mjs`](https://github.com/quirq-ai/project-films/blob/main/wildfire/src/scenes/11-the-edge.mjs) · code · 4595 bytes

### 12-close.mjs

12 · Close. Dawn returns over a replay of the hook: the same live run from the 14:00
ignition to midnight, large at first, then settling above the name as the HUD counts the
acres again (0 to 2,248, the clip's own "Area burned"). The name draws its outline on
"Wildfire" and fills; the tagline lands on "fire's"; the address arrives after the last
word. No maker credit (the app's site names none).

[`wildfire/src/scenes/12-close.mjs`](https://github.com/quirq-ai/project-films/blob/main/wildfire/src/scenes/12-close.mjs) · code · 4110 bytes

### _kit.mjs

Shared by the wildfire scenes (build time only; motion() stays self-contained). Copied from
the galaxy film (clip, overlay, callout styles) and the book film (mount). still(): a crop
of a real capture in a mount. CROP is in the file's own pixels, M is the mount on screen (x,
y, w; the height follows the crop). X and Y map file pixels to screen pixels for callouts.
clip(): a real recorded clip in a mount.

[`wildfire/src/scenes/_kit.mjs`](https://github.com/quirq-ai/project-films/blob/main/wildfire/src/scenes/_kit.mjs) · code · 6346 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

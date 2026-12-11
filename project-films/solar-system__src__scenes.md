<!-- quirq-wiki-generated repo=project-films dir=solar-system/src/scenes -->

# project-films / solar-system/src/scenes

Source: [solar-system/src/scenes](https://github.com/quirq-ai/project-films/tree/main/solar-system/src/scenes) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### 01-eighty-eight-days.mjs

01 · Eighty-eight days (the hook). The live app's own view, recorded frame by frame on 10
Dec 2026 with time at 31.6 days a second (the slider at 10^1.5): Mercury laps the Sun in
under 3 seconds while Saturn creeps. On "Mercury" a ring picks Mercury up and follows it
(its label positions, logged per frame); its lap time lands on "eighty-eight". On "Saturn" a
second ring takes Saturn; its lap time lands on "twenty-nine".

[`solar-system/src/scenes/01-eighty-eight-days.mjs`](https://github.com/quirq-ai/project-films/blob/main/solar-system/src/scenes/01-eighty-eight-days.mjs) · code · 5595 bytes

### 02-solar-system.mjs

02 · Solar System. The name lands on "Solar", the promise under it, beside the live app as
it opens (10 Dec 2026, 09:12 UTC on its own clock, time running at 2 days a second).
Callouts on the words: the app's own subtitle ("Real orbital mechanics from a mean-element
ephemeris") on "ephemeris", the eclipse predictor panel on "predictor". Their labels sit
above the mount with short leaders down to what they name.

[`solar-system/src/scenes/02-solar-system.mjs`](https://github.com/quirq-ai/project-films/blob/main/solar-system/src/scenes/02-solar-system.mjs) · code · 3909 bytes

### 04-the-clock.mjs

04 · The clock. The live app at 1000x625, recorded frame by frame (10 Dec 2026): it opens on
the current moment, Dec 10, 2026 04:27 UTC, running at 2 days a second. On "slider" the
thumb is dragged to its left end (0.2 hrs / sec: 10^-2 days, 14.4 minutes, page.tsx:66 to
:68, :178 to :186), held there on "minutes", then flung to its right end (0.99 yrs / sec:
10^2.56 = 363 days) on "almost a year".

[`solar-system/src/scenes/04-the-clock.mjs`](https://github.com/quirq-ai/project-films/blob/main/solar-system/src/scenes/04-the-clock.mjs) · code · 5976 bytes

### 05-two-numbers.mjs

05 · Two numbers. The elements plate engraves the app's eight orbits at its own radii; the
table of the two numbers lands on "two numbers"; the J2000.0 positions (hollow) on "noon",
as the HUD counts back to day 0; Saturn's starting angle L0 on "where it stood"; and on "how
far it moves" the accent sweeps Saturn's n · t since J2000 (329.1°) while the planets take
today's places (filled) and the HUD counts forward to day 9,839.

[`solar-system/src/scenes/05-two-numbers.mjs`](https://github.com/quirq-ai/project-films/blob/main/solar-system/src/scenes/05-two-numbers.mjs) · code · 2306 bytes

### 06-sun-and-moon.mjs

06 · The Sun and the Moon. The terms plate engraves every periodic term the app adds to the
Sun's and the Moon's mean motion, each the wave it really makes from 10 Dec 2026, to one
scale: the headers and small terms first, then on "largest" the accent, the biggest term of
each (1.913° for the Sun, 6.289° and 5.128° for the Moon). ephemeris.ts:22 to :57. Provides
a default export as the module's public entry.

[`solar-system/src/scenes/06-sun-and-moon.mjs`](https://github.com/quirq-ai/project-films/blob/main/solar-system/src/scenes/06-sun-and-moon.mjs) · code · 1278 bytes

### 08-the-tilt.mjs

08 · The tilt (night). The nodes plate, a side view not to scale: the Sun's edge, three new
moons, the Earth. The Moon's orbit tilts on "tilts" (5.1°, drawn larger); the shadow passes
over the Earth on "above" and under it on "below"; on "node" the accent, the one that lands,
with its words on "shadow". The tilt: solar-system.tsx:207 to :246 (5.145°) and
ephemeris.ts:51 (5.128°); the nodes' 18.6 years: ephemeris.ts:59 to :62.

[`solar-system/src/scenes/08-the-tilt.mjs`](https://github.com/quirq-ai/project-films/blob/main/solar-system/src/scenes/08-the-tilt.mjs) · code · 1900 bytes

### 09-the-scan.mjs

09 · The scan (night). The scan plate is the predictor's own run from the live capture's
"today" (10 Dec 2026, 04:26 UTC): the Moon's latitude for 66 days, the 0.95° central band
hatched. On "steps" the first guess lands on 7 Jan 2027 (latitude −2.87°, a miss) with
GUESS, REFINE and TEST; on the second "new moon" the step of one synodic month with STEP; on
"falls" 6 Feb 2027 (−0.33°); on "within" the accent, the 1.45° limit.

[`solar-system/src/scenes/09-the-scan.mjs`](https://github.com/quirq-ai/project-films/blob/main/solar-system/src/scenes/09-the-scan.mjs) · code · 2406 bytes

### 10-predict.mjs

10 · Predict (night). Two real stills of the live app at 1000x625, paused at Dec 10, 2026
04:26 UTC (10 Dec 2026): before and just after a click on "Predict next solar eclipse". The
clock is ringed on "today", the button on "passes"; the HUD passes the January miss (9,868)
and the result lands as the voice reaches "February": Feb 6, 2027, 15:52 UTC, central (total
or annular), Moon lat −0.33° (page.tsx:201 to :232).

[`solar-system/src/scenes/10-predict.mjs`](https://github.com/quirq-ai/project-films/blob/main/solar-system/src/scenes/10-predict.mjs) · code · 4669 bytes

### 11-jump.mjs

11 · Jump (night). The live app at 1600x1000, recorded frame by frame (10 Dec 2026), paused
on Dec 10, 2026 04:27 UTC with the prediction showing.

[`solar-system/src/scenes/11-jump.mjs`](https://github.com/quirq-ai/project-films/blob/main/solar-system/src/scenes/11-jump.mjs) · code · 4032 bytes

### 12-twelve-for-twelve.mjs

12 · Twelve for twelve (night). The check plate: the app's predictor asked twelve times in a
row from the live capture's "today", each search starting just after the last hit (as
Predict does after a Jump). Each stem lands in turn from "Ask" to "2031" while the HUD
follows the eclipse days (9,898 to 11,640); on "match" the accent, NASA's type for the same
day, with a tick for each.

[`solar-system/src/scenes/12-twelve-for-twelve.mjs`](https://github.com/quirq-ai/project-films/blob/main/solar-system/src/scenes/12-twelve-for-twelve.mjs) · code · 2932 bytes

### 13-close.mjs

13 · Close (dawn). The callback: the opening orbits return in a small mount, live at 31.6
days a second (orbits.mp4 frames 30 to 329, cropped to the inner planets and Saturn). The
name draws its outline on "Solar" and fills; "the sky on a clock" lands on "sky", "the next
eclipse, one click away" on "next"; the live address arrives on "click"; the maker's credit
settles under it (Made by QuirqAI, with the quirq mark) as the voice ends.

[`solar-system/src/scenes/13-close.mjs`](https://github.com/quirq-ai/project-films/blob/main/solar-system/src/scenes/13-close.mjs) · code · 5653 bytes

### _kit.mjs

Shared by the scenes (build time only; motion() stays self-contained). Copied from the
galaxy film. still(): a crop of a real capture in a mount. CROP is in the file's own pixels,
M is the mount on screen (x, y, w; the height follows the crop). X and Y map file pixels to
screen pixels for callouts. clip(): a real recorded clip in a mount.

[`solar-system/src/scenes/_kit.mjs`](https://github.com/quirq-ai/project-films/blob/main/solar-system/src/scenes/_kit.mjs) · code · 3540 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

<!-- quirq-wiki-generated repo=project-films dir=solar-system/assets/plates/src -->

# project-films / solar-system/assets/plates/src

Source: [solar-system/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/solar-system/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### check.mjs

check: TWELVE FOR TWELVE. The app's predictor asked twelve times in a row (each search
starts just after the last eclipse it found, as Predict does after a Jump: page.tsx:100 to
:102), from the live capture's "today". Each stem is the Moon's latitude at that new moon
(the code's own number); a filled dot is "central", a hollow one "partial" (ephemeris.ts:100
to :116).

[`solar-system/assets/plates/src/check.mjs`](https://github.com/quirq-ai/project-films/blob/main/solar-system/assets/plates/src/check.mjs) · code · 4257 bytes

### elements.mjs

elements: TWO NUMBERS. The app's planets (solar-system.tsx:40 to :49) seen from above the
ecliptic: each orbit a circle at the app's own compressed radius 13 × au^0.45, each planet
set by two numbers, its longitude L0 at J2000.0 and its daily motion n, so that L = L0 + n ·
t (ephemeris.ts:120 to :122). Hollow dots: J2000.0. Filled dots: 10 Dec 2026, 04:26 UTC (t =
9,839.68). The accent is Saturn's own n · t since J2000: 329.1°, 0.91 of a lap.

[`solar-system/assets/plates/src/elements.mjs`](https://github.com/quirq-ai/project-films/blob/main/solar-system/assets/plates/src/elements.mjs) · code · 5512 bytes

### eph.mjs

The app's ephemeris, transcribed line for line from .src/experiments/lib/ephemeris.ts
(quirq-ai/experiments, branch space/solar-system, 3ae9b6f) so the plates are drawn from the
code's own numbers. Only the types are dropped. FACTS.md records the check that this file
and the TypeScript original give the same results.

[`solar-system/assets/plates/src/eph.mjs`](https://github.com/quirq-ai/project-films/blob/main/solar-system/assets/plates/src/eph.mjs) · code · 4592 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`solar-system/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/solar-system/assets/plates/src/example.mjs) · code · 2455 bytes

### keyed.mjs

Keyed groups (after the book film's plates): parts of a plate that a scene reveals on a word
of its own, kept out of the five layers so k.drawPlate leaves them alone. Each group is
written as <g class="K K-<key> t-<tone>"> after the layers, its labels in a nested stroke-
less group; the scene draws its strokes with k.draw and fades its text in on the word. Tones
(main, det, con, acc) take their colour from the scene's CSS.

[`solar-system/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/solar-system/assets/plates/src/keyed.mjs) · code · 1293 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`solar-system/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/solar-system/assets/plates/src/lib.mjs) · code · 9082 bytes

### nodes.mjs

nodes: THE TILT. A side view, not to scale, of three new moons: the Sun's edge at left, the
Earth at right, the Moon between them. The Moon's orbit is tilted about 5.1° to the Sun's
path (the app draws it at 5.145°, solar-system.tsx:207 to :246; its main latitude term is
5.128°, ephemeris.ts:51), so at most new moons the Moon sits above or below that path and
its shadow passes over or under the Earth.

[`solar-system/assets/plates/src/nodes.mjs`](https://github.com/quirq-ai/project-films/blob/main/solar-system/assets/plates/src/nodes.mjs) · code · 4751 bytes

### scan.mjs

scan: THE SCAN. What findNextSolarEclipse (ephemeris.ts:103 to :117) does from the live
capture's "today" (10 Dec 2026, 04:26 UTC): guess the next new moon from the Moon's phase
(it gains 12.190749° a day on the Sun), pin it down by halving a ±2.5 day bracket 50 times
(refineNewMoon, :73 to :88), and test the Moon's latitude there: under 1.45° is an eclipse,
under 0.95° a central one (:100 to :102).

[`solar-system/assets/plates/src/scan.mjs`](https://github.com/quirq-ai/project-films/blob/main/solar-system/assets/plates/src/scan.mjs) · code · 5311 bytes

### terms.mjs

terms: MORE CARE FOR THE SUN AND MOON. Every periodic term the app adds to the Sun's and the
Moon's mean motion (ephemeris.ts:22 to :57), each drawn as the wave it really makes, to one
scale (10 px a degree), from 10 Dec 2026: the Sun's three over a year, the Moon's six in
longitude and four in latitude over 60 days. The accent is the largest term of each. node
assets/plates/src/terms.mjs.

[`solar-system/assets/plates/src/terms.mjs`](https://github.com/quirq-ai/project-films/blob/main/solar-system/assets/plates/src/terms.mjs) · code · 2647 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

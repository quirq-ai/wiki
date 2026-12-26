<!-- quirq-wiki-generated repo=project-films dir=chromium-deps/assets/plates/src -->

# project-films / chromium-deps/assets/plates/src

Source: [chromium-deps/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/chromium-deps/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### apart-geo.mjs

Where the pieces of the browser stand when it is pulled apart (plate "apart", frames 01 and
17). A sheet i steps back from the window stands at (ox + wx * i, oy + wy * i). Notable
exports: `V`, `turned`, `PARTS`, `foot`, `FRONT`.

[`chromium-deps/assets/plates/src/apart-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/assets/plates/src/apart-geo.mjs) · code · 1289 bytes

### apart.mjs

Plates "front" and "apart". front: a plain browser window, facing us, with a scanned letter
open in it. apart: the same window turned and pulled apart along one axis, the way an
assembly drawing shows a machine: the frame, then one sheet for each project, then many more
behind. node assets/plates/src/apart.mjs.

[`chromium-deps/assets/plates/src/apart.mjs`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/assets/plates/src/apart.mjs) · code · 7494 bytes

### both-geo.mjs

Frame 10: the shelf stands in the middle (moved by SHIFT, shelf-geo.mjs); a desk computer on
the left and a laptop on the right, each with its file, its label and its jar. Notable
exports: `COL`, `FILE`, `CARD`, `JAR`, `PLANK`, `cardX`, `jarX`, `MACH`.

[`chromium-deps/assets/plates/src/both-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/assets/plates/src/both-geo.mjs) · code · 714 bytes

### both.mjs

Plate "both": two machines that share one shelf. Each has the same file above it, the same
label on its counter, and a jar: the desk's is full, the laptop's is still empty (frame 10).
node assets/plates/src/both.mjs.

[`chromium-deps/assets/plates/src/both.mjs`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/assets/plates/src/both.mjs) · code · 2859 bytes

### compile-geo.mjs

Where the strip above the map stands in frame 08, and the compiler's entry in frame 15.
Notable exports: `CARD`, `LAP8`, `ENTRY`.

[`chromium-deps/assets/plates/src/compile-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/assets/plates/src/compile-geo.mjs) · code · 335 bytes

### compile.mjs

Plate "compile": what compiling is, in one strip: code, and the piece made from it; beside
it a laptop with a working day to fill (frame 08). node assets/plates/src/compile.mjs.

[`chromium-deps/assets/plates/src/compile.mjs`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/assets/plates/src/compile.mjs) · code · 1917 bytes

### entry.mjs

Plate "entry": the strip of the file that names the compiler (frame 15). node
assets/plates/src/entry.mjs.

[`chromium-deps/assets/plates/src/entry.mjs`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/assets/plates/src/entry.mjs) · code · 493 bytes

### hatch-geo.mjs

Frame 11: three serving hatches. Whoever asks stands at the first one, always in the same
place. Notable exports: `H1`, `H2`, `H3`, `BUB`, `WHO`, `PROG`, `FILE`.

[`chromium-deps/assets/plates/src/hatch-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/assets/plates/src/hatch-geo.mjs) · code · 637 bytes

### hatch.mjs

Plate "hatch": a row of serving hatches with the shelf behind them, somebody who asks, the
build program, the code they ask about and what they say (frame 11). node
assets/plates/src/hatch.mjs.

[`chromium-deps/assets/plates/src/hatch.mjs`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/assets/plates/src/hatch.mjs) · code · 3422 bytes

### home-geo.mjs

Frame 16: home at night. A desk by lamplight on the left, with a shelf of its own on the
wall; on the right first the file and the open code, then Chrome's own shelf. Notable
exports: `TABLE`, `LAP`, `MINI`, `WALL`, `ORIG`, `REPO`, `COPY`, `H16`, and 1 more.

[`chromium-deps/assets/plates/src/home-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/assets/plates/src/home-geo.mjs) · code · 959 bytes

### home.mjs

Plate "home": a desk at home at night, a shelf with nothing on it yet, the file and the open
code that anyone can copy, and Chrome's own shelf (frame 16). node
assets/plates/src/home.mjs.

[`chromium-deps/assets/plates/src/home.mjs`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/assets/plates/src/home.mjs) · code · 5913 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`chromium-deps/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic. In this
film a plate is the size of the picture, 1920x1080, so that a place in a plate is a place on
the screen.

[`chromium-deps/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/assets/plates/src/lib.mjs) · code · 9188 bytes

### makers.mjs

Plate "makers": the machines that filled the shelf, two desk computers and two laptops, two
on either side of it (frame 09). node assets/plates/src/makers.mjs.

[`chromium-deps/assets/plates/src/makers.mjs`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/assets/plates/src/makers.mjs) · code · 693 bytes

### morning-geo.mjs

Frame 13: the morning of 3 December to scale, 40 pixels a minute, from 09:12 to 09:52.
Notable exports: `PER`, `T`, `BAR`, `SPAN`, `STRIP`, `WIN13`.

[`chromium-deps/assets/plates/src/morning-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/assets/plates/src/morning-geo.mjs) · code · 673 bytes

### morning.mjs

Plate "morning": half an hour of 3 December 2026, to scale. The changed line at one end, the
browser at the other, the build between them (frame 13; times from lab/records.txt). node
assets/plates/src/morning.mjs.

[`chromium-deps/assets/plates/src/morning.mjs`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/assets/plates/src/morning.mjs) · code · 2145 bytes

### pair-geo.mjs

Where frame 02's two windows stand (both 640 x 490, at scale 1). Notable exports: `LEFT`,
`ROW`.

[`chromium-deps/assets/plates/src/pair-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/assets/plates/src/pair-geo.mjs) · code · 223 bytes

### pair.mjs

Plate "pair": two people, two browser windows with room for a list (frame 02). node
assets/plates/src/pair.mjs.

[`chromium-deps/assets/plates/src/pair.mjs`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/assets/plates/src/pair.mjs) · code · 774 bytes

### parts.mjs

The things this film draws more than once: the browser's window, the scanned letter, the
laptop, the desk computer, the jar. Each takes a pen (pen.mjs) and returns { main, det }
strokes. Classes the scenes colour (src/scenes/_look.mjs): surf (paper white), paper (the
page's own ground, so that a thing hides what is behind it), shade (a light tint), solid
(filled, no stroke).

[`chromium-deps/assets/plates/src/parts.mjs`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/assets/plates/src/parts.mjs) · code · 16052 bytes

### pen.mjs

A pen that draws a thing in its own flat units and puts it on the plate through one
transform, so that the same letter, window or sheet can be drawn facing us or turned, with
every stroke at its full weight either way. All the shapes are affine, so curves stay
curves. Notable exports: `pen`, `flat`.

[`chromium-deps/assets/plates/src/pen.mjs`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/assets/plates/src/pen.mjs) · code · 3373 bytes

### robot-geo.mjs

Frame 06: the file's roll, cut short, under a rail; a robot on the rail; a day of 24 hours.
Notable exports: `X`, `PITCH`, `row`, `col`, `RAIL`, `BOT_W`, `DAY`, `hour`.

[`chromium-deps/assets/plates/src/robot-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/assets/plates/src/robot-geo.mjs) · code · 708 bytes

### robot.mjs

Plate "robot": the file on its rollers, a rail above it, and the robot that rewrites one
line: a plotter's carriage with two dials and a pen (frame 06). node
assets/plates/src/robot.mjs.

[`chromium-deps/assets/plates/src/robot.mjs`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/assets/plates/src/robot.mjs) · code · 3233 bytes

### scan-geo.mjs

Frame 05: the letter, the loupe, two rows of dots and two bars. Notable exports: `steps`,
`LET`, `LOUPE`, `DOT`, `BAR`, `STRIP`, `black`.

[`chromium-deps/assets/plates/src/scan-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/assets/plates/src/scan-geo.mjs) · code · 1545 bytes

### scan.mjs

Plate "scan": a scanned letter under a loupe, two copies of the same rows of dots, and two
bars on one scale (frame 05). node assets/plates/src/scan.mjs.

[`chromium-deps/assets/plates/src/scan.mjs`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/assets/plates/src/scan.mjs) · code · 2512 bytes

### scroll-geo.mjs

The long file of frame 04 as a paper roll between two rollers. Notable exports: `X`,
`PITCH`, `LINE`, `col`, `DESK`.

[`chromium-deps/assets/plates/src/scroll-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/assets/plates/src/scroll-geo.mjs) · code · 571 bytes

### scroll.mjs

Plate "scroll": the file as one long roll of paper, the exact copy one of its lines stands
for, and two machines that follow it (frame 04). node assets/plates/src/scroll.mjs.

[`chromium-deps/assets/plates/src/scroll.mjs`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/assets/plates/src/scroll.mjs) · code · 1948 bytes

### shelf-geo.mjs

The shelf of finished pieces: 4 boards of 8 places, 31 jars (the pieces of the toy browser)
and one place left over. It is drawn at X; frame 10 moves it to the middle of the picture.
Notable exports: `SH`, `SHW`, `place`, `MINE`, `BIG`, `TAG`, `SHIFT`, `MAKERS`, and 1 more.

[`chromium-deps/assets/plates/src/shelf-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/assets/plates/src/shelf-geo.mjs) · code · 1610 bytes

### shelf.mjs

Plate "shelf": a pantry shelf of finished pieces, every jar with its label, and one place
whose jar is missing (frames 09, 10 and 16). Plate "bigjar": one jar up close, its label
still to be written (frame 09). node assets/plates/src/shelf.mjs.

[`chromium-deps/assets/plates/src/shelf.mjs`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/assets/plates/src/shelf.mjs) · code · 4533 bytes

### whole-geo.mjs

Frame 17: the browser, whole again, between the two halves of the answer: the file and the
shelf. Notable exports: `WHOLE`, `FILE17`, `SHELF17`, `MID`.

[`chromium-deps/assets/plates/src/whole-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/assets/plates/src/whole-geo.mjs) · code · 461 bytes

### whole.mjs

Plate "whole": the file and the shelf, the two halves of the answer, on either side of the
browser (frame 17). node assets/plates/src/whole.mjs.

[`chromium-deps/assets/plates/src/whole.mjs`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/assets/plates/src/whole.mjs) · code · 1741 bytes

_Generated 2026-12-26 12:01 UTC from `main`._

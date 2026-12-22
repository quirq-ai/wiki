<!-- quirq-wiki-generated repo=project-films dir=pierre/lab -->

# project-films / pierre/lab

Source: [pierre/lab](https://github.com/quirq-ai/project-films/tree/main/pierre/lab) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### cap.mjs

How tall will a browser let one element be? Asks for 391,316,711 px, the height DiffsHub
counted for the Linux v6.0 to v7.0 change, and reads back what it got. node lab/cap.mjs.

[`pierre/lab/cap.mjs`](https://github.com/quirq-ai/project-films/blob/main/pierre/lab/cap.mjs) · code · 1515 bytes

### count.mjs

The counting behind the film, done again here from the real list: the 76,872 files of the
Linux v6.0 to v7.0 change, as lab/live.mjs saved them from diffshub.com (name, lines to lay
out, pieces). It uses none of DiffsHub's code.

[`pierre/lab/count.mjs`](https://github.com/quirq-ai/project-films/blob/main/pierre/lab/count.mjs) · code · 5368 bytes

### draw.mjs

What does it cost to put every line on a page, and what does it cost to count them instead?
A local page with made-up lines, in the headless Chrome already on this Mac. Nothing here is
DiffsHub's code: it is the idea with everything else taken away.

[`pierre/lab/draw.mjs`](https://github.com/quirq-ai/project-films/blob/main/pierre/lab/draw.mjs) · code · 5441 bytes

### first.mjs

How long until the first code is on the screen, for a change of two files and for a change
of 76,872? Opens each on diffshub.com in turn, signed out, with a new empty profile every
time, and stops as soon as code is drawn, so the big change is not downloaded here. node
lab/first.mjs [runs].

[`pierre/lab/first.mjs`](https://github.com/quirq-ai/project-films/blob/main/pierre/lab/first.mjs) · code · 3156 bytes

### live.mjs

Opens one public change on diffshub.com, signed out, in the headless Chrome already on this
Mac, and writes down what the page has counted and what it has drawn while it loads. Then it
scrolls: a wheel step, jumps to parts of the list, and a sweep past the slide-back point.
node lab/live.mjs <path on diffshub.com> <label> [--max 400] [--size 1600x1000] [--shots]
Counts (files, drawn files, drawn rows, heights) repeat from run to run.

[`pierre/lab/live.mjs`](https://github.com/quirq-ai/project-films/blob/main/pierre/lab/live.mjs) · code · 16603 bytes

### out.txt

Txt file `out.txt`. Every number in the film that was measured here, as the programs in this
folder printed it. 2026-12-16. MacBook Pro, Apple M4 Max, 48 GB, macOS 15.4. Google Chrome
for Testing 153.0.8010.12, headless, window 1600 x 1000, a new empty profile, signed out.
The Mac was busy with other work (load 25 to 60), so the times are upper ends; the counts do
not depend on it. "Elements" are the HTML elements on the page, shadow ro.

[`pierre/lab/out.txt`](https://github.com/quirq-ai/project-films/blob/main/pierre/lab/out.txt) · code · 13115 bytes

### shots.mjs

The real screens the film shows, taken again for it (same Chrome, window and empty profile
as the other programs here): node lab/shots.mjs race [runs] both pages from the moment they
are opened until the first code is drawn, every frame the browser paints, with its time node
lab/shots.mjs tall the code around the halfway point, in a taller window, so the film can
scroll over real lines.

[`pierre/lab/shots.mjs`](https://github.com/quirq-ai/project-films/blob/main/pierre/lab/shots.mjs) · code · 5136 bytes

_Generated 2026-12-22 13:04 UTC from `main`._

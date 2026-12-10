<!-- quirq-wiki-generated repo=project-films dir=docs/src/scenes -->

# project-films / docs/src/scenes

Source: [docs/src/scenes](https://github.com/quirq-ai/project-films/tree/main/docs/src/scenes) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### 01-pick-a-command.mjs

01 · Pick a command. The hook: a real recording of the live home page (docs.quirq.dev, 10
Dec 2026, 2x, scripts/rec2x.mjs). At 0.43 s qq test is picked from the list; the command
types itself and its four PASS lines arrive with the recorded waits (home-qq.json:169 to
198: 0.684, 0.168, 2.72 cut to 1.5, 1.074 s). A ring marks the pick; a bracket marks the
output on "plays back"; the info bar's own Recorded badge is underlined on "real".

[`docs/src/scenes/01-pick-a-command.mjs`](https://github.com/quirq-ai/project-films/blob/main/docs/src/scenes/01-pick-a-command.mjs) · code · 2878 bytes

### 02-quirq-docs.mjs

02 · quirq docs. The hook's terminal stays as 01 left it (its last recorded frame, as a
still) and sinks to a ghost; the name draws its outline on "quirq" and fills; the home
page's own headline (docs-home.tsx:80) sets under it: "qq and xo," on "qq", "one command at
a time." on "one". Provides a default export as the module's public entry.

[`docs/src/scenes/02-quirq-docs.mjs`](https://github.com/quirq-ai/project-films/blob/main/docs/src/scenes/02-quirq-docs.mjs) · code · 2770 bytes

### 04-the-recorder.mjs

04 · The recorder. The recorder plate (scripts/videos/recorder.py and its specs, FACTS.md
"The recorder"): the three stations engrave first, then the parts arrive as the narrator
names them: the spec's steps on "recorded", the real terminal on "real", the throwaway home
and the dropped variables on "throwaway", the recording's events on "keeping", and every dt
with its time line on "timing". Provides a default export as the module's public entry.

[`docs/src/scenes/04-the-recorder.mjs`](https://github.com/quirq-ai/project-films/blob/main/docs/src/scenes/04-the-recorder.mjs) · code · 1811 bytes

### 05-three-sources.mjs

05 · Three sources. A real recording of the live home page (10 Dec 2026, 2x): on the xo tab,
xo projects is picked (at about 1.2 s) and plays back under its stand-in note.

[`docs/src/scenes/05-three-sources.mjs`](https://github.com/quirq-ai/project-films/blob/main/docs/src/scenes/05-three-sources.mjs) · code · 3150 bytes

### 06-type-one.mjs

06 · Type one. A real recording of the live home page (10 Dec 2026, 2x), the terminal pane
only: qq status is typed (0.47 to 1.27 s) and entered (1.73 s); it is a known command, an
Example, so its output plays back under the example note (2.33 s). Then xo ops is typed and
entered (4.67 s): not in this replay, Try xo --version, or type help (home-terminal.tsx:260
to 266).

[`docs/src/scenes/06-type-one.mjs`](https://github.com/quirq-ai/project-films/blob/main/docs/src/scenes/06-type-one.mjs) · code · 3365 bytes

### 07-matching.mjs

07 · Matching. The match plate (home-terminal.tsx, FACTS.md "Matching"): the three columns
engrave first, then norm()'s rule and result arrive on "trimmed", the accepts Map's real
rows and its count on "sixty" (the HUD turns to ACCEPTED · FORMS 60), the not-found branch
on "miss", run(id) struck on "nothing", and the suggestion and how it is picked on
"suggests". Provides a default export as the module's public entry.

[`docs/src/scenes/07-matching.mjs`](https://github.com/quirq-ai/project-films/blob/main/docs/src/scenes/07-matching.mjs) · code · 2065 bytes

### 09-a-journey.mjs

09 · A journey. A real recording of the live page Try it: your first build (10 Dec 2026, 2x,
viewport 1600 x 700): Run this step is pressed on each of the five steps in turn (0.30,
1.98, 3.83, 10.54 and 11.33 s) and each replays from first-build.json, then ticks off (1.87,
3.17, 9.87, 10.6 and 12.57 s); the test step takes its six seconds.

[`docs/src/scenes/09-a-journey.mjs`](https://github.com/quirq-ai/project-films/blob/main/docs/src/scenes/09-a-journey.mjs) · code · 4924 bytes

### 10-one-recording.mjs

10 · One recording. The journey plate (journey.tsx, try-first-build.mdx, first-build.json;
FACTS.md "Journeys"): the three columns engrave first, then the five steps point into the
one recording on "point", the 1.5 s cap crosses the test step's waits on "wait", and on
"forty-one" each wait is drawn as replayed with the totals, 41.4 s recorded and 6.0 s
replayed.

[`docs/src/scenes/10-one-recording.mjs`](https://github.com/quirq-ai/project-films/blob/main/docs/src/scenes/10-one-recording.mjs) · code · 1950 bytes

### 11-the-pages.mjs

11 · The pages. Two crops of the live site's sidebars (10 Dec 2026, 2x stills): the qq
section (content/docs/meta.json: 14 pages under /docs) and the xo section
(content/docs/xo/meta.json: 8 pages under /docs/xo). The HUD counts PAGES up to 22 on
"twenty-two"; the two section names set on "two sections"; each sidebar gets its bracket and
its count on its own word, qq then xo.

[`docs/src/scenes/11-the-pages.mjs`](https://github.com/quirq-ai/project-films/blob/main/docs/src/scenes/11-the-pages.mjs) · code · 2924 bytes

### 12-close.mjs

12 · Close. The hook's terminal returns as a ghost, drifting back; the two ways in set on
their words (pick a command on "Pick", type one on "type"); the name draws its outline on
"quirq" and fills (the HUD returns to COMMANDS 46); the home page's headline on "qq"; the
live address after "time"; the maker's credit settles under it (MADE BY QuirqAI, with the q
mark). Then stillness while the music resolves.

[`docs/src/scenes/12-close.mjs`](https://github.com/quirq-ai/project-films/blob/main/docs/src/scenes/12-close.mjs) · code · 6490 bytes

### _kit.mjs

Shared by the docs scenes (build time only; motion() stays self-contained). still(): a crop
of a real capture in a mount. CROP is in the capture's 1x pixels (capW wide; the file itself
is the 2x capture, for sharpness), M is the mount on screen (x, y, w; the height follows the
crop). X and Y map 1x capture pixels to screen pixels for callouts. clip(): a real recorded
clip in a mount, cropped the same way.

[`docs/src/scenes/_kit.mjs`](https://github.com/quirq-ai/project-films/blob/main/docs/src/scenes/_kit.mjs) · code · 4851 bytes

_Generated 2026-12-10 21:30 UTC from `main`._

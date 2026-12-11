<!-- quirq-wiki-generated repo=project-films dir=paper/src/scenes -->

# project-films / paper/src/scenes

Source: [paper/src/scenes](https://github.com/quirq-ai/project-films/tree/main/paper/src/scenes) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### 01-a-few-lines.mjs

01 · A few lines. The open is the live app's own blank page ("Make room for a thought.",
index.html:63), recorded in this film's session (10 Dec 2026, tools/session/run.log): five
pen strokes make a paper plane. The clip is the canvas region (page x 311 to 1565, y 100 to
770) at 1:1, held on its first frame for 0.64 s so the page sits blank while the narrator
starts. The HUD counts each stroke as the pen lifts (the session's marks, run.log).

[`paper/src/scenes/01-a-few-lines.mjs`](https://github.com/quirq-ai/project-films/blob/main/paper/src/scenes/01-a-few-lines.mjs) · code · 2066 bytes

### 02-this-is-paper.mjs

02 · This is Paper. The whole page, as the session left it after the plane (a1-plane), then
after the flight path and LET IT FLI were drawn (a2-fli): one still dissolves into the next
on "sketches", and the HUD counts on to 46 strokes (tools/session/paper-backup.json). On
"Paper" a ring finds the app's name. On "saved on your device" the camera moves down to the
sidebar's own words, "Just you and your ideas.

[`paper/src/scenes/02-this-is-paper.mjs`](https://github.com/quirq-ai/project-films/blob/main/paper/src/scenes/02-this-is-paper.mjs) · code · 3554 bytes

### 04-pen-and-eraser.mjs

04 · Pen and eraser. Recorded live in the session (10 Dec 2026, run.log marks): E picks the
eraser, one stroke takes the I out of LET IT FLI, P picks the pen up again, three strokes
make a Y, T picks text, a click opens the box and "fold, throw, try again." is typed and
added. The shortcuts are app.js:473-474 (p pen, e eraser, t text) and the toolbar's own
titles say so ("Pen (P)", "Eraser (E)", "Text (T)", index.html:65).

[`paper/src/scenes/04-pen-and-eraser.mjs`](https://github.com/quirq-ai/project-films/blob/main/paper/src/scenes/04-pen-and-eraser.mjs) · code · 4748 bytes

### 05-a-stroke.mjs

05 · A stroke. The plate "stroke" (assets/plates/src/stroke.mjs): the plane's first stroke
as the session's backup holds it, 26 points of x and y; the points pop along the line on
"points". Below, on "eraser", the eraser's own record and its band over the I; on "cut" the
band fills in the accent and the I underneath goes faint, as destination-out cuts the ink
(app.js:213-215). Provides a default export as the module's public entry.

[`paper/src/scenes/05-a-stroke.mjs`](https://github.com/quirq-ai/project-films/blob/main/paper/src/scenes/05-a-stroke.mjs) · code · 2190 bytes

### 06-saved.mjs

06 · Saved. The plate "saved" (assets/plates/src/saved.mjs): lift the pen, and the calls run
in order to IndexedDB, which draws on in the accent on "IndexedDB"; the browser's edge takes
the accent on "browser"; on "Nothing" the way out is drawn shut beside the zero list (no
fetch, XMLHttpRequest, WebSocket or sendBeacon in app.js or storage.js; 12 requests in the
session, all GET, none with a body). The HUD's LOCAL · 0 · UPLOADS glows and locks.

[`paper/src/scenes/06-saved.mjs`](https://github.com/quirq-ai/project-films/blob/main/paper/src/scenes/06-saved.mjs) · code · 1833 bytes

### 07-close-and-reload.mjs

07 · Close and reload. Three stills from the session (run.log): the page just before the
browser was closed (a8-final), the same profile opened again in a new browser (b1-reopened),
and that page reloaded (b2-reloaded). Under each, what IndexedDB read back at that moment:
51 elements, 50 strokes and 1 text (tools/session/idb-1, idb-2, idb-3). The narrator says
"close the tab"; the session closed the whole browser, which is the harder case.

[`paper/src/scenes/07-close-and-reload.mjs`](https://github.com/quirq-ai/project-films/blob/main/paper/src/scenes/07-close-and-reload.mjs) · code · 2770 bytes

### 08-back-up.mjs

08 · Back up. First the real Export menu from the session (e1-menu: "Save note as image PNG"
and "Back up all notes JSON", index.html:57), the button ringed on "export" and the backup
item on "backup", then the toast the click raised (e2-toast: "Notebook backup downloaded.
Keep it somewhere safe.", app.js:370).

[`paper/src/scenes/08-back-up.mjs`](https://github.com/quirq-ai/project-films/blob/main/paper/src/scenes/08-back-up.mjs) · code · 3919 bytes

### 09-close.mjs

09 · Close. The page as the session left it (a8-final) on "a blank page that remembers",
sinking to a ghost; the name draws its outline on "Paper" and fills; the app's own caption,
"A little room to think" (index.html:42), lands on "little"; the live address settles under
it. No maker credit: no file the app serves names one (SERIES.md, FACTS.md). Then stillness
while the music resolves. Provides a default export as the module's public entry.

[`paper/src/scenes/09-close.mjs`](https://github.com/quirq-ai/project-films/blob/main/paper/src/scenes/09-close.mjs) · code · 3554 bytes

### _kit.mjs

Shared by the Paper scenes (build time only; motion() stays self-contained). Every capture
comes from one session on the live app (10 Dec 2026, a fresh browser profile,
tools/steps.mjs final, tools/session/run.log; FACTS.md). Page coordinates are CSS pixels of
the 1600 x 1000 page; stills are kept at 2x (3200 wide) with a 1x copy. mount(): a crop of a
still in a mount.

[`paper/src/scenes/_kit.mjs`](https://github.com/quirq-ai/project-films/blob/main/paper/src/scenes/_kit.mjs) · code · 4644 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

<!-- quirq-wiki-generated repo=project-films dir=quirq-orbit/src/scenes -->

# project-films / quirq-orbit/src/scenes

Source: [quirq-orbit/src/scenes](https://github.com/quirq-ai/project-films/tree/main/quirq-orbit/src/scenes) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### 01-open.mjs

01 · Fifty-one inside one globe. The live home page (10 Dec 2026, no sign-in), recorded for
14 s after a 9 s settle (orbit-long.mp4): five dot-pattern globes on a slow ring. The count
lands first ("Fifty-one", the Work globe's 51 repositories, js/repos.js); on "blue" a ring
finds the Work globe (#4d8dff, js/content.js) and follows it round the orbit (tools/track.py
on the recording, smoothed).

[`quirq-orbit/src/scenes/01-open.mjs`](https://github.com/quirq-ai/project-films/blob/main/quirq-orbit/src/scenes/01-open.mjs) · code · 4510 bytes

### 03-drag.mjs

03 · Drag the sky. A real drag on the live home page (10 Dec 2026, drag2.mp4): after a 9 s
settle the mouse presses on empty sky at page (1480, 560), drags to (1030, 470) over 1.2 s
and lets go; 2.6 s after the press it moves to (1300, 720) and rests. The ring swings with
the drag and coasts to rest (js/scene.js:363-365, :423); the Research globe drifts under the
resting pointer and swells to 1.08 (:435-444).

[`quirq-orbit/src/scenes/03-drag.mjs`](https://github.com/quirq-ai/project-films/blob/main/quirq-orbit/src/scenes/03-drag.mjs) · code · 5543 bytes

### 04-panels.mjs

04 · A panel each. Three live captures (10 Dec 2026, opened by their links #process,
#research, #notes, no sign-in), stacked in one mount and dissolved on their names: each
globe opens a panel beside it, with its own count. Process is five tiles written in
js/content.js:86-121; Research and Notes are generated from quirq.ai (js/research.js,
js/writing.js headers).

[`quirq-orbit/src/scenes/04-panels.mjs`](https://github.com/quirq-ai/project-films/blob/main/quirq-orbit/src/scenes/04-panels.mjs) · code · 4712 bytes

### 05-work.mjs

05 · Work. A real click on the live home page (10 Dec 2026, open-work.mp4): 0.8 s in, the
Work globe's label is clicked (page 1264, 333); the ring swings Work to the front and its
panel opens on the "Try it live" tab, 14 repositories (defaultCat 'live', js/content.js:65).
The clip starts 0.3 s in, so the click lands on "Work".

[`quirq-orbit/src/scenes/05-work.mjs`](https://github.com/quirq-ai/project-films/blob/main/quirq-orbit/src/scenes/05-work.mjs) · code · 4732 bytes

### 06-xo.mjs

06 · XO. A real click on the live home page (10 Dec 2026, open-xo.mp4): 0.8 s in, the XO
globe's label is clicked (page 1288, 511).

[`quirq-orbit/src/scenes/06-xo.mjs`](https://github.com/quirq-ai/project-films/blob/main/quirq-orbit/src/scenes/06-xo.mjs) · code · 3763 bytes

### 08-dots.mjs

08 · A globe of dots (night). The globe plate (assets/plates/src/globe.mjs, from
js/scene.js:71-110): the frame of the canvas, the sphere and the side view draw first; on
"icon" the Work icon's mask outlines itself on its 256 px canvas; on "canvas" its size; on
"covers" the icon is laid on the sphere (the accent arrow, the 0.66 span); on "dot" the 418
front dots appear, ring by ring from the bottom; on "835" the back face and the count.

[`quirq-orbit/src/scenes/08-dots.mjs`](https://github.com/quirq-ai/project-films/blob/main/quirq-orbit/src/scenes/08-dots.mjs) · code · 2460 bytes

### 09-nobuild.mjs

09 · No build step (night).

[`quirq-orbit/src/scenes/09-nobuild.mjs`](https://github.com/quirq-ai/project-films/blob/main/quirq-orbit/src/scenes/09-nobuild.mjs) · code · 2295 bytes

### 10-list.mjs

10 · The list (night).

[`quirq-orbit/src/scenes/10-list.mjs`](https://github.com/quirq-ai/project-films/blob/main/quirq-orbit/src/scenes/10-list.mjs) · code · 2259 bytes

### 11-close.mjs

11 · Close. Dawn returns over a ghost of the home page from the open (home-a, a live capture
of 10 Dec 2026). On "blue" the open's ring finds the Work globe again and its 51 returns on
"fifty-one"; both leave on "underneath". The name draws its outline on "quirq" and fills;
the open's promise returns under it; the live address arrives on "live"; the maker's credit
settles under it (Made by QuirqAI, with the quirq mark).

[`quirq-orbit/src/scenes/11-close.mjs`](https://github.com/quirq-ai/project-films/blob/main/quirq-orbit/src/scenes/11-close.mjs) · code · 6723 bytes

### _kit.mjs

Shared by the quirq orbit scenes (build time only; motion() stays self-contained). still():
a crop of a real capture in a mount. CROP is in the capture's 1x pixels (1600x1000; the 2x
file is used for sharpness), M is the mount on screen (x, y, w; the height follows the
crop). X and Y map page pixels to screen pixels for callouts.

[`quirq-orbit/src/scenes/_kit.mjs`](https://github.com/quirq-ai/project-films/blob/main/quirq-orbit/src/scenes/_kit.mjs) · code · 8019 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

<!-- quirq-wiki-generated repo=project-films dir=xo-labs/src/scenes -->

# project-films / xo-labs/src/scenes

Source: [xo-labs/src/scenes](https://github.com/quirq-ai/project-films/tree/main/xo-labs/src/scenes) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### 01-five-globes.mjs

01 · Five globes. The hook: a real recording of the live site (10 Dec 2026, a 2400x1000
window, no sign-in), its orbit turning on its own. The mount crops the orbit clear of the
hero text. The HUD counts the globes on "Five"; on "orbit" the ring they ride is traced over
the site's own faint dashed ring (projected with the site's camera, _orbit.mjs, which
matches this recording to about 2 px).

[`xo-labs/src/scenes/01-five-globes.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-labs/src/scenes/01-five-globes.mjs) · code · 1996 bytes

### 02-this-is-xo-labs.mjs

02 · This is XO Labs. A still of the live home page (10 Dec 2026, 1600x1000 at 2x, no sign-
in): the hero, its line under it and the orbit beside them. On "XO" a box finds the intro
card's "XO Labs"; on "builds" the camera pushes in on the hero, and the site's own line is
underlined as the narrator says it: "workspaces for AI agents", "the platform to launch",
"and manage them" (js/content.js heroSub).

[`xo-labs/src/scenes/02-this-is-xo-labs.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-labs/src/scenes/02-this-is-xo-labs.mjs) · code · 3303 bytes

### 04-a-globe-of-dots.mjs

04 · A globe of dots. The globe plate (js/scene.js and js/icons.js): the sphere engraves on
"sphere"; the icon's chevrons on "icon"; on "sampled" its 281 front dots land row by row
while the HUD counts them, and the enlarged dot (radius R x 0.0155, six sides) on
"hexagons", with the total, 562, once the back face is named; the rim and its formula on
"rim"; the glow shell on "glow". Provides a default export as the module's public entry.

[`xo-labs/src/scenes/04-a-globe-of-dots.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-labs/src/scenes/04-a-globe-of-dots.mjs) · code · 2739 bytes

### 05-drag-to-explore.mjs

05 · Drag to explore. A real recording of the live site (10 Dec 2026, 2400x1000, no sign-
in): a pointer pressed at (1250, 800) and dragged right to (1490, 790) in 60 moves over 1.3
s (the screencast draws no cursor, so the callout draws its path in step with it). The orbit
swings, then eases back into its slow turn. The clip starts 0.38 s in, so the press lands on
"Drag". Provides a default export as the module's public entry.

[`xo-labs/src/scenes/05-drag-to-explore.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-labs/src/scenes/05-drag-to-explore.mjs) · code · 2915 bytes

### 06-one-tilted-ring.mjs

06 · One tilted ring. The orbit plate (js/scene.js): the ring and the five globes as the
site's camera sees them engrave first, with the radius and the slow turn; the tilt on
"tilted"; the drag's two formulas on "drag"; the spin axis on "spin"; the decay curve, 0.04
to the power of t, on "fades"; what is left after a second, 4%, on "second". Provides a
default export as the module's public entry.

[`xo-labs/src/scenes/06-one-tilted-ring.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-labs/src/scenes/06-one-tilted-ring.mjs) · code · 1793 bytes

### 07-click-a-globe.mjs

07 · Click a globe. A real recording of the live site (10 Dec 2026, 1600x1000 at 1.5x, no
sign-in): the Products globe is clicked at (1298, 653) 2.30 s in; the orbit turns it to the
front and its panel slides in. The clip starts 1.64 s in, so the tap lands on "Click a
globe".

[`xo-labs/src/scenes/07-click-a-globe.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-labs/src/scenes/07-click-a-globe.mjs) · code · 4152 bytes

### 08-a-panel-each.mjs

08 · A panel each. The panels plate (js/content.js, js/main.js): the five globes with their
own dots engrave first; on "opens" each sends its address (#work and so on) down to a panel;
then each panel draws as the narrator names it, with its title, its count and the first
words of its intro, its items as cards, tiles or videos. The HUD counts the panels. Provides
a default export as the module's public entry.

[`xo-labs/src/scenes/08-a-panel-each.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-labs/src/scenes/08-a-panel-each.mjs) · code · 1998 bytes

### 09-close.mjs

09 · Close. The callback: the opening orbit returns as a drawing (a diagram, not a screen):
the tilted ring, and on "Five globes" its five globes in their content order and sizes
(js/content.js), named on "sections". The XO mark and the name draw on "XO"; the site's own
words, "workspaces for AI agents" (its eyebrow and hero line), on "workspaces"; the live
address on "Drag", with the site's own instruction.

[`xo-labs/src/scenes/09-close.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-labs/src/scenes/09-close.mjs) · code · 6577 bytes

### _kit.mjs

Shared by the scenes (build time only; motion() stays self-contained). From xo-
builders/src/scenes/_kit.mjs (still, clip, overlay, PL), with galaxy's keyed tones and xo-
space's dark-screen halo and XO mark. still(): a crop of a real capture in a mount. CROP is
in the file's own pixels (img is the file's size), M is the mount on screen (x, y, w; the
height follows the crop).

[`xo-labs/src/scenes/_kit.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-labs/src/scenes/_kit.mjs) · code · 5869 bytes

### _orbit.mjs

The site's own camera and orbit, replayed at build time so callouts and plates can trace the
real ring (experiments/xo-orbit/js/scene.js, served unchanged at the live URL). Build time
only; a scene's motion() is serialised on its own and can import nothing.

[`xo-labs/src/scenes/_orbit.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-labs/src/scenes/_orbit.mjs) · code · 3523 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

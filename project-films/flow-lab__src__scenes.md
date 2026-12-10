<!-- quirq-wiki-generated repo=project-films dir=flow-lab/src/scenes -->

# project-films / flow-lab/src/scenes

Source: [flow-lab/src/scenes](https://github.com/quirq-ai/project-films/tree/main/flow-lab/src/scenes) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### 01-the-wake.mjs

01 · The wake (the hook). The live app, Around a cylinder at its defaults, Vorticity view,
recorded frame by frame at 1x model time (10 Dec 2026, t* 26.07 onward): the wake behind the
cylinder swings from side to side and sheds swirls, orange one way, blue the other.

[`flow-lab/src/scenes/01-the-wake.mjs`](https://github.com/quirq-ai/project-films/blob/main/flow-lab/src/scenes/01-the-wake.mjs) · code · 4988 bytes

### 02-flow-lab.mjs

02 · Flow Lab (the promise). The name and the promise beside the whole live app (10 Dec
2026, Around a cylinder at its defaults, Dye view, t* 29.92; the crop starts below the page
heading, which joins Navier and Stokes with an en dash).

[`flow-lab/src/scenes/02-flow-lab.mjs`](https://github.com/quirq-ai/project-films/blob/main/flow-lab/src/scenes/02-flow-lab.mjs) · code · 3663 bytes

### 04-four-experiments.mjs

04 · Four experiments. The app's real experiment picker at left (its four live states, one
per experiment, so its own highlight moves with each word), and the four experiments in a 2
by 2 grid, waiting faintly and lighting up on their words, each the live app (10 Dec 2026):
Around a cylinder in Vorticity (t* 26), Through an opening in Velocity (t* 15.03), Vortex
pair in Vorticity (t* 4.00), Free exploration in Dye after one stir (t* 4.88).

[`flow-lab/src/scenes/04-four-experiments.mjs`](https://github.com/quirq-ai/project-films/blob/main/flow-lab/src/scenes/04-four-experiments.mjs) · code · 3283 bytes

### 05-stir.mjs

05 · Stir. The live app, Free exploration in the Dye view (10 Dec 2026), recorded frame by
frame at 1x: a real mouse drag across the box 0.67 s in (page (560, 720) through (700, 560),
(860, 520), (1000, 600) to (1080, 720), over 0.83 s). The stroke's own path draws in step
with the drag; a drag adds a push of pointer movement × 24 × stir strength (fluid.ts:160 to
:166, page.tsx:66).

[`flow-lab/src/scenes/05-stir.mjs`](https://github.com/quirq-ai/project-films/blob/main/flow-lab/src/scenes/05-stir.mjs) · code · 4415 bytes

### 06-tune.mjs

06 · Tune. Two live clips side by side (10 Dec 2026, Vorticity view, each restarted and run
to t* 30 first), each with its real slider moved with the arrow keys: left, viscosity up to
0.00300, Re 42, and the wake lies still (measured: no swing at all); right, inlet speed up
to 1.20 at the default viscosity, Re 720, and it swings every 0.849 t* (measured; 1.713 at
Re 360).

[`flow-lab/src/scenes/06-tune.mjs`](https://github.com/quirq-ai/project-films/blob/main/flow-lab/src/scenes/06-tune.mjs) · code · 4220 bytes

### 07-fields.mjs

07 · Fields. One paused state of the live app (10 Dec 2026, Around a cylinder at its
defaults, paused at t* 30.02), seen through the app's own field tabs: Dye, then Velocity,
Pressure and Vorticity on their words, each the real screen with its own legend. The list at
right repeats each legend's title and range (speed 0 to 0.89, relative pressure ±0.24,
vorticity ±28.79, read off the screens).

[`flow-lab/src/scenes/07-fields.mjs`](https://github.com/quirq-ai/project-films/blob/main/flow-lab/src/scenes/07-fields.mjs) · code · 3946 bytes

### 09-the-grid.mjs

09 · The grid (night). The grid plate: the 1.9 by 1 box with all 152 by 80 cells
(fluid.ts:14 to :15), the cylinder as its staircase of 220 whole cells (fluid.ts:155 to
:159), and one cell lifted into an inset (h = 1/80). The column count draws on "152", the
row count on "80", the centre dots (p) on "pressure", the face arrows (u, v) on "velocity":
a staggered grid (fluid.ts:7).

[`flow-lab/src/scenes/09-the-grid.mjs`](https://github.com/quirq-ai/project-films/blob/main/flow-lab/src/scenes/09-the-grid.mjs) · code · 1811 bytes

### 10-one-step.mjs

10 · One step (night). The step plate: the app's own equation on top, its terms bracketed to
three panels in the order the code runs them (fluid.ts:127 to :146): carry (semi-Lagrangian:
look back by dt u, blend the 4 nearest, :114 to :126), smooth (explicit diffusion, a = ν dt
/ h² at most 0.22, :96 to :113), correct (the pressure projection, next plate); the dt rule
under them (:129).

[`flow-lab/src/scenes/10-one-step.mjs`](https://github.com/quirq-ai/project-films/blob/main/flow-lab/src/scenes/10-one-step.mjs) · code · 2163 bytes

### 11-the-pressure-solve.mjs

11 · The pressure solve (night). The pressure plate (fluid.ts:80 to :95): a patch of cells
and the order one sweep visits them (row by row, in place); one cell enlarged with its net
outflow d, the push c = −1.75 d / s on each open face, p += (h / dt) c; the app's own live
RMS divergence before and after (1.4e-1, 1.6e-2). Under them, the app's real "Pressure
iterations 45" control (the notes panel, live 10 Dec 2026).

[`flow-lab/src/scenes/11-the-pressure-solve.mjs`](https://github.com/quirq-ai/project-films/blob/main/flow-lab/src/scenes/11-the-pressure-solve.mjs) · code · 2708 bytes

### 12-the-edges.mjs

12 · The edges (night). The edges plate for the channel experiments (fluid.ts:52 to :72):
the inlet face held at U (:56) on "enters", the last column copied outward with zero
pressure beyond (:57 to :58, :90) on "leaves", walls and the cylinder that stop flow through
them and let it slide (free-slip, :60 to :72) on "slides", closed boxes on "walls".

[`flow-lab/src/scenes/12-the-edges.mjs`](https://github.com/quirq-ai/project-films/blob/main/flow-lab/src/scenes/12-the-edges.mjs) · code · 2981 bytes

### 13-close.mjs

13 · Close (dawn). The callback: the opening wake returns in a small mount (the same live
recording, later on: t* 38 onward, 1x). The name draws its outline on "Flow" and fills;
"watch · stir · tune" lands word by word; the live address arrives on "live"; the maker's
credit settles under it (Made by QuirqAI, with the quirq mark) as the voice ends. Then
stillness while the music resolves. Provides a default export as the module's public entry.

[`flow-lab/src/scenes/13-close.mjs`](https://github.com/quirq-ai/project-films/blob/main/flow-lab/src/scenes/13-close.mjs) · code · 5176 bytes

### _kit.mjs

Shared by the Flow Lab scenes (build time only; motion() stays self-contained). Copied from
the galaxy film's kit and extended for a light app on paper. still(): a crop of a real
capture in a mount. CROP is in the page's own 1x pixels (the file is the 2x capture), M is
the mount on screen (x, y, w; the height follows the crop). X and Y map page pixels to
screen pixels for callouts. clip(): a real recorded clip in a mount.

[`flow-lab/src/scenes/_kit.mjs`](https://github.com/quirq-ai/project-films/blob/main/flow-lab/src/scenes/_kit.mjs) · code · 5821 bytes

_Generated 2026-12-10 21:30 UTC from `main`._

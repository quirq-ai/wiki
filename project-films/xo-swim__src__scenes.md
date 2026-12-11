<!-- quirq-wiki-generated repo=project-films dir=xo-swim/src/scenes -->

# project-films / xo-swim/src/scenes

Source: [xo-swim/src/scenes](https://github.com/quirq-ai/project-films/tree/main/xo-swim/src/scenes) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### 01-many-agents.mjs

01 · Many agents. The plate "attention" (assets/plates/src/attention.mjs): four projects
draw on, their agents light on "agents", every agent's line runs to one person on "one
person"; on "compute" the note says most work only needs an agent (README.md:5, "Everything
that only needs an agent stays quiet"); on "attention" the few lines that need the person
draw in the accent and the quiet ones fall back (design-research/01-thesis.md:3).

[`xo-swim/src/scenes/01-many-agents.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-swim/src/scenes/01-many-agents.mjs) · code · 2559 bytes

### 02-this-is-xo-swim.mjs

02 · This is xo-swim. The whole Home screen, dark by default (index.html:7), from the LOCAL
RUN (FACTS.md: HEAD b9181e0 against a stand-in with made-up data). The codename lands on
"xo-swim" with its expansion from README.md:3, "Smart Work & Ideas Management"; a ring finds
the product's own brand on "XO Space's"; on "attention" a line underlines the screen's own
headline, "Four things are worth your time." (js/app.js:344).

[`xo-swim/src/scenes/02-this-is-xo-swim.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-swim/src/scenes/02-this-is-xo-swim.mjs) · code · 3708 bytes

### 04-home.mjs

04 · Home. The middle of the Home screen from the LOCAL RUN (FACTS.md), dark by default. On
"next" a ring finds "Your next move", the first of the ranked asks ("best trade first",
js/content.js:49); on "costs" its effort label, "Glance ~5 s", which the code calls "5 s of
you" (js/content.js:12); on "two" a frame closes round the "Then" rows, at most two
(js/app.js:287), with "+1 more" under them.

[`xo-swim/src/scenes/04-home.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-swim/src/scenes/04-home.mjs) · code · 3020 bytes

### 05-the-ranking.mjs

05 · The ranking.

[`xo-swim/src/scenes/05-the-ranking.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-swim/src/scenes/05-the-ranking.mjs) · code · 2954 bytes

### 06-needs-you.mjs

06 · Needs you. The decision panel from the LOCAL RUN (FACTS.md) with Details open. On "One"
a ring finds "1 of 4": one card, the rest wait in the rail (js/decide.js:906-912). On
"evidence" the camera moves down to the card's own evidence: the exact command and the
thread's checklist (README.md:8). On "no" two dimension lines measure "Allow once" and
"Deny": the same size (js/kit.js:13, "no" is as cheap as "yes"; both 271 px wide).

[`xo-swim/src/scenes/06-needs-you.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-swim/src/scenes/06-needs-you.mjs) · code · 4908 bytes

### 07-the-decision-kit.mjs

07 · The decision kit. The plate "kit" (assets/plates/src/kit.mjs) on one time ruler. On
"undone" any decision's 3 s commit window with Undo draws, then SENT on "seconds"
(js/kit.js:14, 22; "Undo for 3 seconds." js/decide.js:312).

[`xo-swim/src/scenes/07-the-decision-kit.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-swim/src/scenes/07-the-decision-kit.mjs) · code · 3866 bytes

### 08-aim-it.mjs

08 · Aim it. The Workspace in the light theme from the LOCAL RUN (FACTS.md): three stills of
one composer.

[`xo-swim/src/scenes/08-aim-it.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-swim/src/scenes/08-aim-it.mjs) · code · 3271 bytes

### 09-no-build-step.mjs

09 · No build step. The plate "serve" (assets/plates/src/serve.mjs). On "build" the note "no
build step, no npm, no CDN" (README.md:15); on "plain" the app's files list on: one
index.html, 3 CSS files, 25 ES modules, serve.py. On "Python" serve.py, 286 lines of the
standard library (serve.py:24, wc -l), with the browser above it: pages down, /api/* up.

[`xo-swim/src/scenes/09-no-build-step.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-swim/src/scenes/09-no-build-step.mjs) · code · 2831 bytes

### 10-close.mjs

10 · Close. The callback: the open's plate "attention" draws on again, faint, on "Many
agents, one person", and sinks to a ghost; the name draws its outline on "xo-swim" and
fills; the tagline, the screen's own promise ("what is worth your time", README.md:5 and
js/app.js:344), lands on "only"; then the repo's address and the credit. No MADE BY QuirqAI:
the repo is not under quirq-ai.

[`xo-swim/src/scenes/10-close.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-swim/src/scenes/10-close.mjs) · code · 5275 bytes

### _kit.mjs

Shared by the xo-swim scenes (build time only; motion() stays self-contained). Every screen
is a LOCAL RUN (FACTS.md): HEAD b9181e0 served from a scratch copy against a stand-in API
with made-up data, captured at 1600 x 1000 (2x files, 1x copies). CROP is in those page
pixels; M is the mount on screen (x, y, w; the height follows). X and Y map page pixels to
screen pixels for callouts. A camera moves the inner .cam, never the mount.

[`xo-swim/src/scenes/_kit.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-swim/src/scenes/_kit.mjs) · code · 2485 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

<!-- quirq-wiki-generated repo=project-films dir=control/assets/plates/src -->

# project-films / control/assets/plates/src

Source: [control/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/control/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### back.mjs

back: THE WAY BACK (F06). The same three stations as dialout. The node writes a signed
result and its log (DESIGN.md:44-47); they travel back through the queue to the controller,
which checks four things before it shows a word (src/controller.js:76-92). The accent is the
node's seal on the result.

[`control/assets/plates/src/back.mjs`](https://github.com/quirq-ai/project-films/blob/main/control/assets/plates/src/back.mjs) · code · 5547 bytes

### clean.mjs

clean: A CLEAN RUN (F11).

[`control/assets/plates/src/clean.mjs`](https://github.com/quirq-ai/project-films/blob/main/control/assets/plates/src/clean.mjs) · code · 6413 bytes

### closed.mjs

closed: EVERY PORT CLOSED. The hook (F01) and the close's ghost (F13). A machine drawn
front-on, its six ports as sockets; a command outside with nowhere to go in. The sockets are
a metaphor for the README's "without opening a port on it" (README.md:3); STORYBOARD.md says
so.

[`control/assets/plates/src/closed.mjs`](https://github.com/quirq-ai/project-films/blob/main/control/assets/plates/src/closed.mjs) · code · 5350 bytes

### dialout.mjs

dialout: BOTH REACH OUT (F04). The controller (alice, as in the local run) and the node
(box) at either side, the shared queue above them (README.md:5-9; DESIGN.md:42-47). The two
outbound connections are the accent.

[`control/assets/plates/src/dialout.mjs`](https://github.com/quirq-ai/project-films/blob/main/control/assets/plates/src/dialout.mjs) · code · 7469 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`control/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/control/assets/plates/src/example.mjs) · code · 2455 bytes

### gates.mjs

gates: FIVE QUESTIONS (F10). A signed job passes the node's checks in the order the code
makes them (src/controlled.js:43-87; DESIGN.md:100-121): run before, signed by a trusted key
(and meant for this node), still fresh, cancelled, allowed by the policy. Each gate is a
keyed group (K-1 to K-5) the scene draws on its word, with its branch down to where the job
stops. The accent is the way through to the run, drawn on "policy".

[`control/assets/plates/src/gates.mjs`](https://github.com/quirq-ai/project-films/blob/main/control/assets/plates/src/gates.mjs) · code · 3926 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`control/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/control/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`control/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/control/assets/plates/src/lib.mjs) · code · 9082 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

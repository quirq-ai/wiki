<!-- quirq-wiki-generated repo=project-films dir=xo-swim/assets/plates/src -->

# project-films / xo-swim/assets/plates/src

Source: [xo-swim/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/xo-swim/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### attention.mjs

attention: ONE PERSON, MANY AGENTS. The idea xo-swim is built on (design-
research/01-thesis.md:3, README.md:5): one person directs many agents across many projects,
and the scarce thing is that person's attention. Four projects, three agents each, every
line running to one person. Most lines are thin (work that only needs an agent stays quiet);
a few are drawn in the accent (the asks that need the person).

[`xo-swim/assets/plates/src/attention.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-swim/assets/plates/src/attention.mjs) · code · 4109 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`xo-swim/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-swim/assets/plates/src/example.mjs) · code · 2455 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`xo-swim/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-swim/assets/plates/src/keyed.mjs) · code · 1020 bytes

### kit.mjs

kit: THE DECISION KIT, on one time ruler (js/kit.js:10-24, 106-124, 150;
js/decide.js:798-812). Any decision waits 3 s in a commit window with Undo, then it is sent.
A destructive ask can only be held: the detail must be on screen 0.3 s, then the button held
1.2 s; the decision then waits in the same 3 s Undo window.

[`xo-swim/assets/plates/src/kit.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-swim/assets/plates/src/kit.mjs) · code · 4751 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`xo-swim/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-swim/assets/plates/src/lib.mjs) · code · 9082 bytes

### rank.mjs

rank: THE RANKING. How Home orders the asks (js/content.js:4-57, js/pacing.js:5-37). Every
ask gets an effort label with its seconds of you (Glance 5 s, Decide 60 s, Think 300 s) and
a leverage estimate, the agent work one answer frees (steps left × 21 agent minutes). Asks
sort by effort first, then by the bid, leverage ÷ effort, highest first.

[`xo-swim/assets/plates/src/rank.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-swim/assets/plates/src/rank.mjs) · code · 5313 bytes

### serve.mjs

serve: NO BUILD STEP. The app is plain files (index.html, 3 CSS files, 25 ES modules in js/;
README.md:15 "no build step, no npm, no CDN"), served by serve.py, 286 lines of Python
standard library (serve.py:1-24).

[`xo-swim/assets/plates/src/serve.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-swim/assets/plates/src/serve.mjs) · code · 5279 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

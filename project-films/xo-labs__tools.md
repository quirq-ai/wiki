<!-- quirq-wiki-generated repo=project-films dir=xo-labs/tools -->

# project-films / xo-labs/tools

Source: [xo-labs/tools](https://github.com/quirq-ai/project-films/tree/main/xo-labs/tools) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### dots.mjs

Counts the dots on each globe of the live XO Labs site, the way the site makes them: it
loads the live page in headless Chrome (GPU on), imports the site's own js/icons.js and runs
a verbatim copy of sampleDots() from js/scene.js:71-110 (the function is private to the
module, so it cannot be called directly). Prints the count per icon and the rings.

[`xo-labs/tools/dots.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-labs/tools/dots.mjs) · code · 4410 bytes

### draws.mjs

Cross-checks tools/dots.mjs against the live page itself: wraps WebGL's instanced draw calls
before the site's scripts run and records the instance counts the scene really draws (one
InstancedMesh of dots per globe, js/scene.js:137). node tools/draws.mjs.

[`xo-labs/tools/draws.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-labs/tools/draws.mjs) · code · 2548 bytes

### geom.mjs

Measures where the live site's words sit on a 1600x1000 page, for the callouts of frames 02
(the hero) and 07 (the Products panel). Reads the DOM only; changes nothing. node
tools/geom.mjs.

[`xo-labs/tools/geom.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-labs/tools/geom.mjs) · code · 3729 bytes

### orbit-shoot.mjs

Captures the live XO Labs site for this film. Built on ../scripts/shoot.mjs (same browser
flags, same 2x shots and 1600x1000 recordings) with the few steps a moving orbit needs,
which shoot.mjs cannot do: find a globe where it is at that moment and press on it.

[`xo-labs/tools/orbit-shoot.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-labs/tools/orbit-shoot.mjs) · code · 8613 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

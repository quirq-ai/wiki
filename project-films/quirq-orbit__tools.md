<!-- quirq-wiki-generated repo=project-films dir=quirq-orbit/tools -->

# project-films / quirq-orbit/tools

Source: [quirq-orbit/tools](https://github.com/quirq-ai/project-films/tree/main/quirq-orbit/tools) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### dots.mjs

Counts the dots on each globe of the live quirq orbit site the way the site makes them, and
exports what the globe plate draws. It loads the live page in headless Chrome, imports the
site's own js/icons.js and runs a copy of sampleDots() from js/scene.js:71-110 (the function
is private to its module, so it cannot be called from outside). Reads only; changes nothing.

[`quirq-orbit/tools/dots.mjs`](https://github.com/quirq-ai/project-films/blob/main/quirq-orbit/tools/dots.mjs) · code · 5351 bytes

### draws.mjs

Cross-checks tools/dots.mjs against what the live page really draws: wraps WebGL's instanced
draw calls before the site's scripts run and records their instance counts (one
InstancedMesh of dots per globe, js/scene.js:134-137). GPU on. Reads only. node
tools/draws.mjs.

[`quirq-orbit/tools/draws.mjs`](https://github.com/quirq-ai/project-films/blob/main/quirq-orbit/tools/draws.mjs) · code · 2294 bytes

### track.py

Finds a globe in a recorded clip by its colour, frame by frame, so a callout can follow it.
Runnable as a script via `if __name__ == '__main__'`. Functions: `frames`, `hue`, `mask_of`,
`main`.

[`quirq-orbit/tools/track.py`](https://github.com/quirq-ai/project-films/blob/main/quirq-orbit/tools/track.py) · code · 4318 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

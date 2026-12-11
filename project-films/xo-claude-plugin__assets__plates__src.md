<!-- quirq-wiki-generated repo=project-films dir=xo-claude-plugin/assets/plates/src -->

# project-films / xo-claude-plugin/assets/plates/src

Source: [xo-claude-plugin/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/xo-claude-plugin/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### doctor.mjs

doctor: FOUR CHECKS, ONE CALL. What `xo_app.py doctor` runs (xo_app.py:236-269,
SKILL.md:17-41, FACTS.md "F05"): xo-launchpad (`--version`), then the sign-in (`auth
status`) only if the CLI is there; docker (`docker version`), then buildx (`docker buildx
version`) only if Docker answered. Each failure carries its fix.

[`xo-claude-plugin/assets/plates/src/doctor.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-claude-plugin/assets/plates/src/doctor.mjs) · code · 3927 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`xo-claude-plugin/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-claude-plugin/assets/plates/src/example.mjs) · code · 2455 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`xo-claude-plugin/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-claude-plugin/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`xo-claude-plugin/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-claude-plugin/assets/plates/src/lib.mjs) · code · 9082 bytes

### password.mjs

password: SHOWN ONCE, NEVER PRINTED.

[`xo-claude-plugin/assets/plates/src/password.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-claude-plugin/assets/plates/src/password.mjs) · code · 6830 bytes

### route.mjs

route: ONE SENTENCE TO A URL. The six steps of the README's own sentence (README.md:3-5):
"it writes a Dockerfile if needed, creates the app, builds for linux/amd64, pushes to
registry.xo.builders, waits for the release and gives you the URL." The upper half stays
empty: the scene sets the sentence there. Keyed: K-1 to K-6, one station each (with the
arrow into it); the URL (K-6) is the accent.

[`xo-claude-plugin/assets/plates/src/route.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-claude-plugin/assets/plates/src/route.mjs) · code · 4323 bytes

### up.mjs

up: ONE HELPER, CREATE TO READY.

[`xo-claude-plugin/assets/plates/src/up.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-claude-plugin/assets/plates/src/up.mjs) · code · 4851 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

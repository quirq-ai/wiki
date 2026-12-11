<!-- quirq-wiki-generated repo=project-films dir=launchpad/assets/plates/src -->

# project-films / launchpad/assets/plates/src

Source: [launchpad/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/launchpad/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### address.mjs

address: ONE ADDRESS.

[`launchpad/assets/plates/src/address.mjs`](https://github.com/quirq-ai/project-films/blob/main/launchpad/assets/plates/src/address.mjs) · code · 5089 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`launchpad/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/launchpad/assets/plates/src/example.mjs) · code · 2455 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`launchpad/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/launchpad/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`launchpad/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/launchpad/assets/plates/src/lib.mjs) · code · 9082 bytes

### release.mjs

release: ONE RELEASE. `app deploy APP --tag latest --wait` as a sequence plate
(cli.py:452-476, wait_release at cli.py:344-357; FACTS.md, F05): two lifelines (xo-launchpad
on this machine, the Launchpad API) and six keyed groups.

[`launchpad/assets/plates/src/release.mjs`](https://github.com/quirq-ai/project-films/blob/main/launchpad/assets/plates/src/release.mjs) · code · 4962 bytes

### signin.mjs

signin: XO SIGNS YOU IN. `xo-launchpad auth login` as a sequence plate (cli.py:542-571,
auth.py:1-19, client.py:70-140; FACTS.md, F08): four lifelines (xo-launchpad, the xo CLI,
xo's credentials file, the Launchpad API) and four keyed groups.

[`launchpad/assets/plates/src/signin.mjs`](https://github.com/quirq-ai/project-films/blob/main/launchpad/assets/plates/src/signin.mjs) · code · 4936 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

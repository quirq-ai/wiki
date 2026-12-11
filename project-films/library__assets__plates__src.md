<!-- quirq-wiki-generated repo=project-films dir=library/assets/plates/src -->

# project-films / library/assets/plates/src

Source: [library/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/library/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### attic.mjs

attic: RETIRE (library:631-652; README.md:40 "squash onto attic, delete the branch"). The
acme/tool branch (the tests' made-up name, test/library.test.js:202-211) with its history;
retire makes one commit on attic holding the branch's last tree, whose only parent is the
attic tip before it (library:643: commit(<tree of head>, tip ? [tip] : [], text)), its
message "Retire acme/tool" (library:642), and deletes the branch (library:648).

[`library/assets/plates/src/attic.mjs`](https://github.com/quirq-ai/project-films/blob/main/library/assets/plates/src/attic.mjs) · code · 4595 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`library/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/library/assets/plates/src/example.mjs) · code · 2455 bytes

### gates.mjs

gates: COPY OR POINTER (library:373-426; README.md:14). The upstream commit, fetched at
depth 1, passes two questions: an open license (15 recognised by their own wording,
library:251-267, or the repo of an account under `owners`, library:375, 384) and size (the
50 MB cap and GitHub's 100 MB file limit, library:385-386). Yes to both: an exact copy.

[`library/assets/plates/src/gates.mjs`](https://github.com/quirq-ai/project-films/blob/main/library/assets/plates/src/gates.mjs) · code · 5865 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`library/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/library/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`library/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/library/assets/plates/src/lib.mjs) · code · 9082 bytes

### shelf.mjs

shelf: ONE REPOSITORY. The library as a bookcase: the cabinet is the repository, each book
is a branch named owner/repo, the card catalog beside it is main (the tool and the index),
and the box on top is attic (the retired). README.md:3. The spines carry example names only
(the README's google-research/timesfm and the tests' made-up acme/... and stranger/code,
FACTS.md): the library holds no project yet.

[`library/assets/plates/src/shelf.mjs`](https://github.com/quirq-ai/project-films/blob/main/library/assets/plates/src/shelf.mjs) · code · 6971 bytes

### slug.mjs

slug: BRANCH NAME = GITHUB SLUG (README.md:9). Left, a project on GitHub (the README's own
example, google-research/timesfm, labelled as such); right, the library's branches: main and
attic (the two reserved names, library:31-32) and one branch per project, named owner/repo.
The accent is the one branch that carries the project's own name, and the arrow that says it
is the same name (its words are the keyed group "same").

[`library/assets/plates/src/slug.mjs`](https://github.com/quirq-ai/project-films/blob/main/library/assets/plates/src/slug.mjs) · code · 3548 bytes

### update.mjs

update: UPDATE (library:574-625; README.md:12-13, 16). One project, acme/tool (the tests'
made-up name), drawn as commits. Upstream has moved from u1 to u2. On the branch: the first
snapshot S1 (an orphan), then your own commit on top.

[`library/assets/plates/src/update.mjs`](https://github.com/quirq-ai/project-films/blob/main/library/assets/plates/src/update.mjs) · code · 5477 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

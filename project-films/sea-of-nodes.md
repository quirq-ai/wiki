<!-- quirq-wiki-generated repo=project-films dir=sea-of-nodes -->

# project-films / sea-of-nodes

Source: [sea-of-nodes](https://github.com/quirq-ai/project-films/tree/main/sea-of-nodes) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`sea-of-nodes/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/sea-of-nodes/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`sea-of-nodes/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/sea-of-nodes/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. One film of the writings batch: one film for each topic of
github.com/sharmasuraj0123/writings. It tells one story out of two articles, "The Sea of
Nodes, explained simply" and "Sea of Nodes: the paper, and what to steal from it", so it has
to stand on its own for someone who will not read them. It plays on qtube and on YouTube.

[`sea-of-nodes/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/sea-of-nodes/BRIEF.md) · code · 5311 bytes

### FACTS.md

Markdown page “Facts”. Checked 16 Dec 2026. Article paths are in the clone at
sharmasuraj0123/writings@ad5445e (.src/writings/chromium/sea-of-nodes/, "the explainer", and
.src/writings/chromium/sea-of-nodes-paper/, "the paper article"). Neither article compiled
the function they use, so the film shows a real compile: lab/run.sh, output in lab/out.txt
(Node 24.21.0 with V8 13.6, and Chrome 159.0.8154.59 with V8 15.9, on an Apple M4 Max with.

[`sea-of-nodes/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/sea-of-nodes/FACTS.md) · code · 13322 bytes

### PUBLISH.md

Markdown document `PUBLISH.md`. title: The sea of nodes: how a compiler picks the order your
code runs in description: A four-line function multiplies, then tests, but the computer runs
the test first, and sometimes doesn't multiply at all. Who changed the order? This film
follows the function through the sea of nodes, the picture some compilers keep instead of a
list of steps, and shows how an order is chosen at the end, what that freedom costs, a.

[`sea-of-nodes/PUBLISH.md`](https://github.com/quirq-ai/project-films/blob/main/sea-of-nodes/PUBLISH.md) · code · 618 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`sea-of-nodes/README.md`](https://github.com/quirq-ai/project-films/blob/main/sea-of-nodes/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “The sea of nodes · A field guide in plates”. Message. This code multiplies,
then tests; the computer runs the test first; who changed the order? Nobody. There wasn't
one yet. The first half takes the typed order apart into what each step needs, and writes an
order only at the end. The second half is the price: whole numbers put the multiply back on
top, and V8 goes back to boxes, while Java can keep the sea.

[`sea-of-nodes/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/sea-of-nodes/STORYBOARD.md) · code · 14629 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`sea-of-nodes/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/sea-of-nodes/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`sea-of-nodes/meta.json`](https://github.com/quirq-ai/project-films/blob/main/sea-of-nodes/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`sea-of-nodes/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/sea-of-nodes/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`sea-of-nodes/package.json`](https://github.com/quirq-ai/project-films/blob/main/sea-of-nodes/package.json) · code · 781 bytes

_Generated 2026-12-24 12:53 UTC from `main`._

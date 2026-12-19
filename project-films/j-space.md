<!-- quirq-wiki-generated repo=project-films dir=j-space -->

# project-films / j-space

Source: [j-space](https://github.com/quirq-ai/project-films/tree/main/j-space) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`j-space/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/j-space/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`j-space/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/j-space/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “The chain”. 1. Question. An AI is asked for the legs on the animal that spins
webs. It says eight. Nobody said spider. What was it thinking about before it answered? 2.
But you can't just look: between the question and the answer there are only layers of
numbers, with no labels. 3. So push the numbers a tiny bit and see which words become more
likely. Do it in a thousand texts and keep the average. 4. Because the average drops w.

[`j-space/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/j-space/BRIEF.md) · code · 4812 bytes

### FACTS.md

Markdown page “Facts”. Checked 16 Dec 2026.

[`j-space/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/j-space/FACTS.md) · code · 11314 bytes

### PUBLISH.md

Markdown document `PUBLISH.md`. title: The J-space: what is an AI thinking before it
answers? description: Ask an AI how many legs the animal that spins webs has, and it says
eight. Nobody said spider, so what was it thinking about? This film follows researchers at
Anthropic as they find the unsaid word in a small space inside their AI, swap it for another
and watch the answer change, and then shows what that space leaves out.

[`j-space/PUBLISH.md`](https://github.com/quirq-ai/project-films/blob/main/j-space/PUBLISH.md) · code · 529 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`j-space/README.md`](https://github.com/quirq-ai/project-films/blob/main/j-space/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “The J-space · A field guide in plates”. Message. Ask an AI for the number of
legs on the animal that spins webs and it says eight. Nobody said spider. The word was there
all the same, two thirds of the way up, in a small space that holds about twenty-five words
at once. Read it, and you see the spider. Change it, and the answer changes. Switch it off,
and the AI still talks, but can no longer work such things out.

[`j-space/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/j-space/STORYBOARD.md) · code · 15335 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`j-space/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/j-space/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`j-space/meta.json`](https://github.com/quirq-ai/project-films/blob/main/j-space/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`j-space/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/j-space/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`j-space/package.json`](https://github.com/quirq-ai/project-films/blob/main/j-space/package.json) · code · 781 bytes

_Generated 2026-12-19 11:08 UTC from `main`._

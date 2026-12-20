<!-- quirq-wiki-generated repo=project-films dir=jepa -->

# project-films / jepa

Source: [jepa](https://github.com/quirq-ai/project-films/tree/main/jepa) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`jepa/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/jepa/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`jepa/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/jepa/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. The JEPA film of the writings batch: one film for each topic of
github.com/sharmasuraj0123/writings. It tells the main idea of the six-part series on JEPA
from start to finish, so it has to stand on its own for someone who will not read the
articles. It plays on qtube and on YouTube.

[`jepa/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/jepa/BRIEF.md) · code · 6168 bytes

### FACTS.md

Markdown page “Facts”. Checked 16 Dec 2026. The articles are in .src/writings/jepa/ (the hub
and six parts, dated 15 Dec 2026). Every paper below was read on arXiv at the version named.
LAB is the film's own run on this Mac, started with lab/run.sh (Python 3.12.7, torch
2.15.0). lab/toy.py trains five seeds of every version: lab/out.txt, lab/data.json.
lab/more.py trains seed 0 again, checks that its descriptions are those of data.json (th.

[`jepa/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/jepa/FACTS.md) · code · 13621 bytes

### PUBLISH.md

Markdown document `PUBLISH.md`. title: How JEPA works: an AI that guesses meaning, not
pixels description: A card covers part of a photo, and you know what is behind it without
drawing it: could a machine learn the world that way? A JEPA tries to, by guessing a
description of the hidden part and never the part itself.

[`jepa/PUBLISH.md`](https://github.com/quirq-ai/project-films/blob/main/jepa/PUBLISH.md) · code · 530 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`jepa/README.md`](https://github.com/quirq-ai/project-films/blob/main/jepa/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “JEPA · A field guide in plates”. Message. A card covers part of a photo, and
you know what is behind it without drawing it. A JEPA learns the same way: it guesses a
description of the hidden part, never the part itself. The first half shows why that is the
better question. The middle shows the trap in it, where the perfect score belongs to the
machine that learned nothing, and two ways out.

[`jepa/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/jepa/STORYBOARD.md) · code · 17426 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`jepa/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/jepa/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`jepa/meta.json`](https://github.com/quirq-ai/project-films/blob/main/jepa/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`jepa/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/jepa/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`jepa/package.json`](https://github.com/quirq-ai/project-films/blob/main/jepa/package.json) · code · 781 bytes

_Generated 2026-12-20 11:20 UTC from `main`._

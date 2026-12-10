<!-- quirq-wiki-generated repo=project-films dir=quirq-orbit -->

# project-films / quirq-orbit

Source: [quirq-orbit](https://github.com/quirq-ai/project-films/tree/main/quirq-orbit) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`quirq-orbit/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/quirq-orbit/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`quirq-orbit/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/quirq-orbit/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. The last film of the quirq project-films series: one narrated
explainer for quirq-orbit, the quirq site as an orbit of globes, live at https://quirq-
orbit-xo-y24ube8.dev.apps.hello-xo.nl. It plays embedded beside the project. A hook frame
shows the live home page and the number that carries the film: 51 repositories inside one
blue globe. Two chapters follow.

[`quirq-orbit/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/quirq-orbit/BRIEF.md) · code · 3424 bytes

### FACTS.md

Markdown page “quirq orbit: the facts”. The single source of truth for the narrator, the
plates and every on-screen label. Every claim here was checked on 10 Dec 2026 against the
code (a read-only clone of github.com/quirq-ai/quirq-orbit at 5f4464c, in .src/quirq-
orbit/), the live site, or the GitHub API. Each fact names where it was checked. When this
file and a README disagree, this file follows the code.

[`quirq-orbit/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/quirq-orbit/FACTS.md) · code · 12902 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`quirq-orbit/README.md`](https://github.com/quirq-ai/project-films/blob/main/quirq-orbit/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “QUIRQ ORBIT · A field guide in plates”. Message. quirq's agency site is a
ring of five globes made of dots. Each opens what it names: panels for Process, Research and
Notes, every public repository for Work, a whole site for XO. Underneath it is plain files:
the browser runs them as written, one tick a frame turns the ring, and a script fills Work
from GitHub.

[`quirq-orbit/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/quirq-orbit/STORYBOARD.md) · code · 7396 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`quirq-orbit/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/quirq-orbit/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`quirq-orbit/meta.json`](https://github.com/quirq-ai/project-films/blob/main/quirq-orbit/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`quirq-orbit/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/quirq-orbit/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`quirq-orbit/package.json`](https://github.com/quirq-ai/project-films/blob/main/quirq-orbit/package.json) · code · 781 bytes

_Generated 2026-12-10 21:30 UTC from `main`._

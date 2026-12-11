<!-- quirq-wiki-generated repo=project-films dir=xo-labs -->

# project-films / xo-labs

Source: [xo-labs](https://github.com/quirq-ai/project-films/tree/main/xo-labs) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`xo-labs/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/xo-labs/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`xo-labs/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/xo-labs/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. One narrated explainer for the XO Labs site, live at https://exp-xo-
orbit-xo-gs1yjdo.dev.apps.hello-xo.nl, in the project-films series (paper field guide, one
night chapter). It shows the orbit of globes, a drag to explore and a globe clicked to open
its part of the story, and its plates carry how the site really works, from its source: how
a globe is made and lit, how the orbit turns and how a drag moves it, and wha.

[`xo-labs/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/xo-labs/BRIEF.md) · code · 3768 bytes

### FACTS.md

Markdown page “XO Labs site: the facts”. The single source of truth for the narrator, the
plates and every on-screen label. There is no repository: the site's source is the local
folder ClaudeWorkspace/experiments/xo-orbit (read only; nothing in it was edited, built or
touched with git).

[`xo-labs/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/xo-labs/FACTS.md) · code · 11727 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`xo-labs/README.md`](https://github.com/quirq-ai/project-films/blob/main/xo-labs/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “XO LABS SITE · A field guide in plates”. Message. XO Labs builds workspaces
for AI agents, and the platform to launch and manage them; its site is an orbit of five
globes, each a section: drag to explore, click a globe to open it.

[`xo-labs/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/xo-labs/STORYBOARD.md) · code · 7015 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`xo-labs/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/xo-labs/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`xo-labs/meta.json`](https://github.com/quirq-ai/project-films/blob/main/xo-labs/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`xo-labs/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/xo-labs/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`xo-labs/package.json`](https://github.com/quirq-ai/project-films/blob/main/xo-labs/package.json) · code · 781 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

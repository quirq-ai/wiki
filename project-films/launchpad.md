<!-- quirq-wiki-generated repo=project-films dir=launchpad -->

# project-films / launchpad

Source: [launchpad](https://github.com/quirq-ai/project-films/tree/main/launchpad) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`launchpad/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/launchpad/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`launchpad/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/launchpad/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. One explainer film of the series in project-films/ for
github.com/quirq-ai/launchpad, the XO Launchpad CLI (xo-launchpad 0.2.0), one of the quirq-
ai repos batch of 11 Dec 2026. It is the terminal: typed commands and their real output, run
from the clone in a scratch virtual environment with an empty HOME, plus plates of what the
code does.

[`launchpad/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/launchpad/BRIEF.md) · code · 4598 bytes

### FACTS.md

Markdown page “XO Launchpad CLI: the facts”. The single source of truth for the narrator,
the plates and every on-screen label.

[`launchpad/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/launchpad/FACTS.md) · code · 19101 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`launchpad/README.md`](https://github.com/quirq-ai/project-films/blob/main/launchpad/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “XO Launchpad CLI · A field guide in plates”. Message. xo-launchpad is one
Python command, standard library only, over the Launchpad API. app create makes an app and
prints its address and three Docker commands; `app deploy --wait` follows one exact release
to ready, failed, replaced or timed out; 23 app commands cover the rest.

[`launchpad/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/launchpad/STORYBOARD.md) · code · 11098 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`launchpad/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/launchpad/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`launchpad/meta.json`](https://github.com/quirq-ai/project-films/blob/main/launchpad/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`launchpad/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/launchpad/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`launchpad/package.json`](https://github.com/quirq-ai/project-films/blob/main/launchpad/package.json) · code · 781 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

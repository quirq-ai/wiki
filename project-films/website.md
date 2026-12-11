<!-- quirq-wiki-generated repo=project-films dir=website -->

# project-films / website

Source: [website](https://github.com/quirq-ai/project-films/tree/main/website) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`website/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/website/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`website/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/website/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. A short field guide to quirq.dev, the quirq home base, for the
project-films portfolio series. Open on the live desktop and its seventeen icons, name the
site with the Home window, then one chapter, "The desktop": where the list of repositories
comes from and how an icon is made from it (plate), an icon opened (live recording), how a
window opens (plate), two windows and the dock (live recording), and how a push to m.

[`website/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/website/BRIEF.md) · code · 2818 bytes

### FACTS.md

Markdown page “quirq.dev (quirq-ai/website): the facts”. The single source of truth for the
narrator, the plates and every on-screen label. Checked on 10 December 2026 against the
shallow clone in .src/website (default branch main, head d2f2306, "Hide the blob avatar
until quirqy is reintroduced (#27)"), GitHub's public API, and the live site at
https://www.quirq.dev, opened without signing in.

[`website/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/website/FACTS.md) · code · 11114 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`website/README.md`](https://github.com/quirq-ai/project-films/blob/main/website/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “QUIRQ.DEV · A field guide in plates”. Message. quirq.dev is the quirq home
base: a desktop that lists every public repository in the quirq-ai organization, live from
GitHub. Repositories with a website become icons; an icon opens its site, or its repository,
in a window keyed by its address; and every push to main is built, tested and put live by
Vercel's GitHub app.

[`website/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/website/STORYBOARD.md) · code · 8211 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`website/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/website/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`website/meta.json`](https://github.com/quirq-ai/project-films/blob/main/website/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`website/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/website/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`website/package.json`](https://github.com/quirq-ai/project-films/blob/main/website/package.json) · code · 781 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

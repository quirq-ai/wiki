<!-- quirq-wiki-generated repo=project-films dir=vercel-activity -->

# project-films / vercel-activity

Source: [vercel-activity](https://github.com/quirq-ai/project-films/tree/main/vercel-activity) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`vercel-activity/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/vercel-activity/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`vercel-activity/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/vercel-activity/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. One film in the quirq-ai repos batch (SERIES.md, 11 Dec 2026), for
the qtube library. Its sibling github-activity (finished, ../github-activity/STORYBOARD.md)
is about gathering public data with a read-only token and a cache. This one leads with what
is different here: the source is a private Vercel account, and the film is about what is cut
away before anything reaches the public page. It does not repeat the sibling.

[`vercel-activity/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/vercel-activity/BRIEF.md) · code · 4829 bytes

### FACTS.md

Markdown page “vercel-activity: the facts”. The single source of truth for the narrator, the
plates and every on-screen label.

[`vercel-activity/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/vercel-activity/FACTS.md) · code · 14891 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`vercel-activity/README.md`](https://github.com/quirq-ai/project-films/blob/main/vercel-activity/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “vercel-activity · A field guide in plates”. Message. vercel-activity puts the
deploys of our workspace's Vercel projects on a public page, while the Vercel account behind
it stays private. Two short lists decide what crosses: workspace.json says which projects
(three of five in the local run), and the code's eight fields per deploy say what of them.

[`vercel-activity/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/vercel-activity/STORYBOARD.md) · code · 12722 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`vercel-activity/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/vercel-activity/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`vercel-activity/meta.json`](https://github.com/quirq-ai/project-films/blob/main/vercel-activity/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`vercel-activity/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/vercel-activity/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`vercel-activity/package.json`](https://github.com/quirq-ai/project-films/blob/main/vercel-activity/package.json) · code · 781 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

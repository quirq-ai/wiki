<!-- quirq-wiki-generated repo=project-films dir=agent-skills -->

# project-films / agent-skills

Source: [agent-skills](https://github.com/quirq-ai/project-films/tree/main/agent-skills) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`agent-skills/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/agent-skills/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`agent-skills/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/agent-skills/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. A field guide to the public repository quirq-ai/agent-skills, for
the series in project-films/ (the quirq-ai repos batch of 11 Dec 2026). It plays on its own
and embedded, like the other films of the series.

[`agent-skills/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/agent-skills/BRIEF.md) · code · 4248 bytes

### FACTS.md

Markdown page “agent-skills: the facts”. The single source of truth for the narrator, the
plates and every on-screen label. Every claim here was checked on 11 Dec 2026 (IST; 10 Dec
about 20:15 UTC) against the clone of the default branch, the repository's public pages,
Claude Code's public docs or the live qtube site. Each fact names where it was checked.

[`agent-skills/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/agent-skills/FACTS.md) · code · 12185 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`agent-skills/README.md`](https://github.com/quirq-ai/project-films/blob/main/agent-skills/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “AGENT-SKILLS · A field guide in plates”. Message. agent-skills is a public
repository of skills. A skill is a folder: a SKILL.md that says what it does, when to use it
and the steps, and whatever it needs beside it. An agent sees only each skill's description
until a request calls for the rest. So far there is one skill, explainer-film, and the film
follows it from the prompt through its ten steps to what comes out.

[`agent-skills/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/agent-skills/STORYBOARD.md) · code · 12690 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`agent-skills/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/agent-skills/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`agent-skills/meta.json`](https://github.com/quirq-ai/project-films/blob/main/agent-skills/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`agent-skills/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/agent-skills/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`agent-skills/package.json`](https://github.com/quirq-ai/project-films/blob/main/agent-skills/package.json) · code · 781 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

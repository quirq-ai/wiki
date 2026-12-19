<!-- quirq-wiki-generated repo=project-films dir=agent-control-plane -->

# project-films / agent-control-plane

Source: [agent-control-plane](https://github.com/quirq-ai/project-films/tree/main/agent-control-plane) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`agent-control-plane/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/agent-control-plane/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`agent-control-plane/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/agent-control-plane/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. One film on the idea behind the article Anatomy of an Agent Control
Plane (quirq.xyz/xo-space): how an app can work with many agents and have none of them built
in. The film shows why that is hard and the one rule that makes it work. It is not a tour of
the article, or of XO Space.

[`agent-control-plane/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/agent-control-plane/BRIEF.md) · code · 4765 bytes

### FACTS.md

Markdown page “Facts”. Checked 16 Dec 2026. "The article" is xo-space/ in the clone at
sharmasuraj0123/writings (.src/writings/), Anatomy of an Agent Control Plane, written about
commit f1fecdd. The code is XO Space (github.com/quirq-ai/xo-space, MIT): paths below are at
v2.3.0 (1d90251, 7 Dec 2026), its newest release. "main" is 66c9348 (15 Dec 2026), read
through the public compare page v2.3.0...main: one commit, 218 files, not yet relea.

[`agent-control-plane/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/agent-control-plane/FACTS.md) · code · 10944 bytes

### PUBLISH.md

Markdown document `PUBLISH.md`. title: The agent control plane: how can one app talk to four
AI agents? description: You can ask four AI agents the same question, but an app has to ask
each one in its own way. This film follows one small question through XO Space, an open
source app whose core may not know its agents' names: Claude Code, Codex, Hermes and
OpenClaw each have a card and a translator, behind one door.

[`agent-control-plane/PUBLISH.md`](https://github.com/quirq-ai/project-films/blob/main/agent-control-plane/PUBLISH.md) · code · 581 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`agent-control-plane/README.md`](https://github.com/quirq-ai/project-films/blob/main/agent-control-plane/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “One door, four agents · A field guide in plates”. Message. You can ask four
AI agents the same thing, but an app has to ask each one in its own way. So how can one app
talk to all four? It doesn't. Its core may not even know their names. It knows one door, and
behind it every agent has its own translator.

[`agent-control-plane/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/agent-control-plane/STORYBOARD.md) · code · 12819 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`agent-control-plane/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/agent-control-plane/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`agent-control-plane/meta.json`](https://github.com/quirq-ai/project-films/blob/main/agent-control-plane/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`agent-control-plane/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/agent-control-plane/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`agent-control-plane/package.json`](https://github.com/quirq-ai/project-films/blob/main/agent-control-plane/package.json) · code · 781 bytes

_Generated 2026-12-19 11:08 UTC from `main`._

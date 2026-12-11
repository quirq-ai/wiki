<!-- quirq-wiki-generated repo=project-films dir=lan -->

# project-films / lan

Source: [lan](https://github.com/quirq-ai/project-films/tree/main/lan) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`lan/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/lan/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`lan/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/lan/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. One narrated explainer for lan (quirq-ai/lan, Go), a film in the
project-films series, the quirq-ai repos batch of 11 Dec 2026. There is no live site: the
screens are the CLI's own output from a LOCAL RUN of a server and two peers on this Mac
(loopback, made-up names, no account), and the path between peers is drawn as plates. Three
chapters between an open and a close.

[`lan/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/lan/BRIEF.md) · code · 3970 bytes

### FACTS.md

Markdown page “lan: the facts”. The single source of truth for the narrator, the plates and
every on-screen label. Checked on 11 Dec 2026 (this Mac's date; 10 Dec 2026 about 21:45 UTC)
against the clone in .src/lan (quirq-ai/lan at cd99993, 2026-10-18, the head of main), and
by running it. Paths below are in .src/lan/. When this file and a README disagree, this file
follows the code. The wiki pages in ClaudeWorkspace/quirq/wiki/lan/ were read as le.

[`lan/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/lan/FACTS.md) · code · 18755 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`lan/README.md`](https://github.com/quirq-ai/project-films/blob/main/lan/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “lan · A field guide in plates”. Message. lan is two Go programs and one JSON
file beside Headscale. One command makes a network and an invite good for one person for a
day; joining spends the invite and gets a five minute key from Headscale; lan up runs
WireGuard inside the program, so a teammate's localhost reaches your dev server or your
folder peer to peer, and nothing is exposed.

[`lan/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/lan/STORYBOARD.md) · code · 11338 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`lan/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/lan/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`lan/meta.json`](https://github.com/quirq-ai/project-films/blob/main/lan/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`lan/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/lan/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`lan/package.json`](https://github.com/quirq-ai/project-films/blob/main/lan/package.json) · code · 781 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

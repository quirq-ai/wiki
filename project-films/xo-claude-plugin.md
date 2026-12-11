<!-- quirq-wiki-generated repo=project-films dir=xo-claude-plugin -->

# project-films / xo-claude-plugin

Source: [xo-claude-plugin](https://github.com/quirq-ai/project-films/tree/main/xo-claude-plugin) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`xo-claude-plugin/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/xo-claude-plugin/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`xo-claude-plugin/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/xo-claude-plugin/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. A field guide to the XO plugin for Claude Code (github.com/quirq-
ai/xo-claude-plugin), one film in the quirq-ai repos batch of 11 Dec 2026, played on qtube
with the other films. It is the deploy flow: from one sentence to a live URL. The sibling
repo quirq-ai/xo-plugins (the xo marketplace with the Launchpad MCP and Agents Hub skills)
has its own film.

[`xo-claude-plugin/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/xo-claude-plugin/BRIEF.md) · code · 3381 bytes

### FACTS.md

Markdown page “XO plugin for Claude Code: the facts”. The single source of truth for the
narrator, the plates and every on-screen label.

[`xo-claude-plugin/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/xo-claude-plugin/FACTS.md) · code · 22201 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`xo-claude-plugin/README.md`](https://github.com/quirq-ai/project-films/blob/main/xo-claude-plugin/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “XO plugin for Claude Code · A field guide in plates”. Message. Install the XO
plugin with two commands and say "deploy this to XO": Claude runs a check that changes
nothing, writes a Dockerfile if the project has none, and one helper creates the app, builds
it for linux/amd64, pushes it to XO's registry and waits for the release, then answers with
the URL, the status and the release number.

[`xo-claude-plugin/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/xo-claude-plugin/STORYBOARD.md) · code · 13021 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`xo-claude-plugin/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/xo-claude-plugin/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`xo-claude-plugin/meta.json`](https://github.com/quirq-ai/project-films/blob/main/xo-claude-plugin/meta.json) · code · 57 bytes

### ord(seg, w, nth = 0) {p

Extensionless file `ord(seg, w, nth = 0) {p`. Runtime: one paused GSAP timeline for the
whole film. Scene modules add their own tweens through the kit `k`; everything continuous
(theme blend, HUD, counter, ruler, captions, cut effects, grain, flicker, aurora) is a pure
function of time written by a single ticker. Seek-safe and deterministic: no clocks, no
unseeded randomness.

[`xo-claude-plugin/ord(seg, w, nth = 0) {p`](https://github.com/quirq-ai/project-films/blob/main/xo-claude-plugin/ord(seg, w, nth = 0) {p) · other · 20988 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`xo-claude-plugin/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/xo-claude-plugin/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`xo-claude-plugin/package.json`](https://github.com/quirq-ai/project-films/blob/main/xo-claude-plugin/package.json) · code · 781 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

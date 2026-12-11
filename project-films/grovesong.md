<!-- quirq-wiki-generated repo=project-films dir=grovesong -->

# project-films / grovesong

Source: [grovesong](https://github.com/quirq-ai/project-films/tree/main/grovesong) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`grovesong/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/grovesong/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`grovesong/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/grovesong/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. One narrated explainer for Grovesong (no public repo; live at
https://liftoff-8-xo-pr6e9fn.apps.hello-xo.nl), in the project-films series. The film is
about sound, so the viewer hears the app's real notes: rendered from the app's own Web Audio
code (cut unchanged from the bundle it serves) in an OfflineAudioContext in headless Chrome,
placed under the moments that play them, with the music bed ducked beneath (FACTS.m.

[`grovesong/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/grovesong/BRIEF.md) · code · 5081 bytes

### FACTS.md

Markdown page “Grovesong: the facts”. The single source of truth for the narrator, the
plates and every on-screen label.

[`grovesong/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/grovesong/FACTS.md) · code · 15932 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`grovesong/README.md`](https://github.com/quirq-ai/project-films/blob/main/grovesong/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “Grovesong · A field guide in plates”. Message. Grovesong is a tiny planet of
230 trees, and every tree plays a note of its own. Nine regions each play one instrument,
built in the browser from oscillators, noise and plucked strings; inside a region the
tallest tree sings lowest and each shorter one climbs a step of D major pentatonic; and the
composer plays the trees you tap, one per beat, booked just ahead on the audio clock.

[`grovesong/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/grovesong/STORYBOARD.md) · code · 11544 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`grovesong/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/grovesong/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`grovesong/meta.json`](https://github.com/quirq-ai/project-films/blob/main/grovesong/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`grovesong/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/grovesong/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`grovesong/package.json`](https://github.com/quirq-ai/project-films/blob/main/grovesong/package.json) · code · 781 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

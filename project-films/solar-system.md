<!-- quirq-wiki-generated repo=project-films dir=solar-system -->

# project-films / solar-system

Source: [solar-system](https://github.com/quirq-ai/project-films/tree/main/solar-system) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`solar-system/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/solar-system/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`solar-system/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/solar-system/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. A short field guide to Solar System for the QuirqAI portfolio. It
opens on the live app running fast (Mercury laps the Sun while Saturn creeps), names the app
and its promise, then two chapters: I "Orbits" (the clock and its speed slider, live; then
plates of the mean-element ephemeris: two numbers per planet from J2000.0, and the Sun's and
Moon's periodic terms) and II "Eclipses" at dusk (a plate of the Moon's tilte.

[`solar-system/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/solar-system/BRIEF.md) · code · 3390 bytes

### FACTS.md

Markdown page “Solar System: the facts”. The single source of truth for the narrator, the
plates and every on-screen label.

[`solar-system/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/solar-system/FACTS.md) · code · 12962 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`solar-system/README.md`](https://github.com/quirq-ai/project-films/blob/main/solar-system/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “SOLAR SYSTEM · A field guide in plates”. Message. The planets are two numbers
each on a real clock; the Sun and the Moon get their largest periodic terms; and because the
Moon's orbit is tilted, the predictor walks new moon by new moon until one is within 1.45°
of the Sun's path. From today that is 6 Feb 2027, and the next twelve match NASA's catalog.

[`solar-system/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/solar-system/STORYBOARD.md) · code · 8845 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`solar-system/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/solar-system/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`solar-system/meta.json`](https://github.com/quirq-ai/project-films/blob/main/solar-system/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`solar-system/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/solar-system/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`solar-system/package.json`](https://github.com/quirq-ai/project-films/blob/main/solar-system/package.json) · code · 781 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

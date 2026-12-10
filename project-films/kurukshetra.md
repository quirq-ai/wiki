<!-- quirq-wiki-generated repo=project-films dir=kurukshetra -->

# project-films / kurukshetra

Source: [kurukshetra](https://github.com/quirq-ai/project-films/tree/main/kurukshetra) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`kurukshetra/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/kurukshetra/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`kurukshetra/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/kurukshetra/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. A short field guide to Kurukshetra for the portfolio. It opens on
the live game: Day 10, wave 1, the Kaurava army (foot, horse and elephants) marching out of
the right camp on the Pandava camp. It names the game and its promise over the real title
screen, then two chapters. I "The war" (real screens from the live game, played with real
key presses and clicks): Sanjaya telling the day before its battle, the seven days.

[`kurukshetra/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/kurukshetra/BRIEF.md) · code · 3552 bytes

### FACTS.md

Markdown page “Kurukshetra: the facts”. The single source of truth for the narrator, the
plates and every on-screen label. Every claim here was checked on 2026-12-10 against.

[`kurukshetra/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/kurukshetra/FACTS.md) · code · 19901 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`kurukshetra/README.md`](https://github.com/quirq-ai/project-films/blob/main/kurukshetra/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “Kurukshetra · A field guide in plates”. Message. Kurukshetra is a tower
defense in the browser told across seven of the eighteen days of the Mahabharata war.
Sanjaya tells each day before its battle; you build defenses in the passes, call down astras
where you point, or press Enter and fight over the shoulder as a hero.

[`kurukshetra/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/kurukshetra/STORYBOARD.md) · code · 10314 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`kurukshetra/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/kurukshetra/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`kurukshetra/meta.json`](https://github.com/quirq-ai/project-films/blob/main/kurukshetra/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`kurukshetra/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/kurukshetra/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`kurukshetra/package.json`](https://github.com/quirq-ai/project-films/blob/main/kurukshetra/package.json) · code · 781 bytes

_Generated 2026-12-10 21:30 UTC from `main`._

<!-- quirq-wiki-generated repo=project-films dir=page-registries -->

# project-films / page-registries

Source: [page-registries](https://github.com/quirq-ai/project-films/tree/main/page-registries) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`page-registries/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/page-registries/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`page-registries/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/page-registries/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “The chain”. 1. Question. Two shrine gates stand by the same shore.
OpenStreetMap draws the one on a road as a gate, and the famous one in the sea as just
another building. How does a page know what to draw? 2. Because the map has never seen
either gate. It only has a list of records: a place, and a label for what is there. Nothing
in the list says how to draw it. 3. So the map has to bring the drawings itself.

[`page-registries/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/page-registries/BRIEF.md) · code · 6451 bytes

### FACTS.md

Markdown page “Facts”. Checked 16 Dec 2026. The article is "A Table With Two Columns" (28
September 2026), in the clone at .src/writings/page-registries/. It gives the idea; the
example is mine, so every fact about the map was checked at its source: OpenStreetMap's
public records, the map style's own files at v6.0.0 and v6.1.0 (github.com/openstreetmap-
carto/openstreetmap-carto, CC0; v6.1.0 is the newest release), the servers' public setti.

[`page-registries/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/page-registries/FACTS.md) · code · 10687 bytes

### PUBLISH.md

Markdown document `PUBLISH.md`. title: Page registries: how does a page know what to draw?
description: Two shrine gates stand by the same shore in Japan, and OpenStreetMap, the map
that anyone can edit, draws one as a gate and the famous one as just another building. This
film follows both gates until we know why: the page never saw a gate, it looked up two
labels in a table with two columns, and it only draws what that table has. Three smaller ga.

[`page-registries/PUBLISH.md`](https://github.com/quirq-ai/project-films/blob/main/page-registries/PUBLISH.md) · code · 664 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`page-registries/README.md`](https://github.com/quirq-ai/project-films/blob/main/page-registries/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “Page registries · A table with two columns”. Message. Two shrine gates stand
by the same shore. The map draws one as a gate and the famous one as just another building.
It never saw either of them: it looked up two labels in a table with two columns, and one of
them said building. Anyone may write a label. The page only draws what its table has.

[`page-registries/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/page-registries/STORYBOARD.md) · code · 12835 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`page-registries/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/page-registries/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`page-registries/meta.json`](https://github.com/quirq-ai/project-films/blob/main/page-registries/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`page-registries/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/page-registries/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`page-registries/package.json`](https://github.com/quirq-ai/project-films/blob/main/page-registries/package.json) · code · 781 bytes

_Generated 2026-12-20 11:20 UTC from `main`._

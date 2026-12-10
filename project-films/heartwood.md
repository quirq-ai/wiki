<!-- quirq-wiki-generated repo=project-films dir=heartwood -->

# project-films / heartwood

Source: [heartwood](https://github.com/quirq-ai/project-films/tree/main/heartwood) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`heartwood/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/heartwood/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`heartwood/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/heartwood/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. One narrated explainer for Heartwood (quirq-ai/heartwood, live at
https://liftoff-7-xo-sscay4t.apps.hello-xo.nl), in the project-films series. Motion is the
product, so six of the nine content scenes are real screen recordings of the live site,
placed in mounts, next to three engraved plates that explain what the motion is made of.

[`heartwood/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/heartwood/BRIEF.md) · code · 4836 bytes

### FACTS.md

Markdown page “Heartwood: the facts”. The single source of truth for the narrator, the
plates and every on-screen label. Every claim here was checked against the code (quirq-
ai/heartwood at a99be46, "Studio: write your own song for the tree", read only in
.src/heartwood/), its README, the scene's own metadata on PlayCanvas's CDN, or the live
product on 10 Dec 2026.

[`heartwood/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/heartwood/FACTS.md) · code · 9264 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`heartwood/README.md`](https://github.com/quirq-ai/project-films/blob/main/heartwood/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “Heartwood · A field guide in plates”. Message. Heartwood is a scanned old
tree, 5.9 million Gaussian splats, that answers music. On every beat a ring of light runs
out from the foot of the trunk and a shader lifts, swells and lights each splat it passes; a
tap sends a ripple and a note, higher up the tree for a higher note; and in the studio you
write the song, six parts of sixteen steps, all in key, shared as a link.

[`heartwood/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/heartwood/STORYBOARD.md) · code · 8857 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`heartwood/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/heartwood/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`heartwood/meta.json`](https://github.com/quirq-ai/project-films/blob/main/heartwood/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`heartwood/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/heartwood/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`heartwood/package.json`](https://github.com/quirq-ai/project-films/blob/main/heartwood/package.json) · code · 781 bytes

_Generated 2026-12-10 21:30 UTC from `main`._

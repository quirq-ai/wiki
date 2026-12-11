<!-- quirq-wiki-generated repo=project-films dir=quantum-lab -->

# project-films / quantum-lab

Source: [quantum-lab](https://github.com/quirq-ai/project-films/tree/main/quantum-lab) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`quantum-lab/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/quantum-lab/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`quantum-lab/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/quantum-lab/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. A short field guide to Quantum Lab for the QuirqAI portfolio. It
opens on one electron fired at two slits (a real recording of the live app), names the lab
and its promise, then two chapters. I "Benches" runs the experiments that show best, for
real, in the live app: the double slit (steady beam, then the which-slit detector),
tunneling, the box of energy levels, a quick trio (uncertainty, spin, Bell's test) and hydr.

[`quantum-lab/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/quantum-lab/BRIEF.md) · code · 3164 bytes

### FACTS.md

Markdown page “Quantum Lab: the facts”. The single source of truth for the narrator, the
plates and every on-screen label. Every claim here was checked against the code, the docs or
the live product on 2026-12-10. Each fact names where it was checked (path:line, a command
and its output, a URL). When this file and a README disagree, this file follows the code.

[`quantum-lab/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/quantum-lab/FACTS.md) · code · 16863 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`quantum-lab/README.md`](https://github.com/quirq-ai/project-films/blob/main/quantum-lab/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “QUANTUM LAB · A field guide in plates”. Message. Every bench is a real
solver: you fire, drag and measure, the code advances the wave (a staggered leapfrog on the
graphics card in two dimensions, Crank-Nicolson in one), and every dot is a fair draw from
the probabilities the wave gives.

[`quantum-lab/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/quantum-lab/STORYBOARD.md) · code · 8681 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`quantum-lab/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/quantum-lab/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`quantum-lab/meta.json`](https://github.com/quirq-ai/project-films/blob/main/quantum-lab/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`quantum-lab/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/quantum-lab/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`quantum-lab/package.json`](https://github.com/quirq-ai/project-films/blob/main/quantum-lab/package.json) · code · 781 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

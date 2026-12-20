<!-- quirq-wiki-generated repo=project-films dir=fabric -->

# project-films / fabric

Source: [fabric](https://github.com/quirq-ai/project-films/tree/main/fabric) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`fabric/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/fabric/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`fabric/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/fabric/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. One film of the writings batch: one film for each topic of
github.com/sharmasuraj0123/writings. It tells the main idea of the five-part series
"Hyperledger Fabric, taken apart" from start to finish, for someone who will not read the
articles. It plays on qtube and on YouTube.

[`fabric/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/fabric/BRIEF.md) · code · 5208 bytes

### FACTS.md

Markdown page “Facts”. Checked 16 Dec 2026. Article paths are in the clone at
sharmasuraj0123/writings@ad5445e (.src/writings/fabric/). The articles read Hyperledger
Fabric v3.1.5 (86c1172b) and Fabric CA v1.5.22 (991439f8). On the day v3.1.5 and v2.5.16
(both June 2026) are still Fabric's newest releases (its release feed).

[`fabric/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/fabric/FACTS.md) · code · 12784 bytes

### PUBLISH.md

Markdown document `PUBLISH.md`. title: How Hyperledger Fabric works: three companies, one
record description: Three companies that don't trust each other want to keep one record.
This film follows a container of coffee that gets sold twice, and shows how each company
checks every sale on its own copy, what the others can still find out about the price, and
why it all rests on one rule: who must sign.

[`fabric/PUBLISH.md`](https://github.com/quirq-ai/project-films/blob/main/fabric/PUBLISH.md) · code · 524 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`fabric/README.md`](https://github.com/quirq-ai/project-films/blob/main/fabric/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “Hyperledger Fabric · A field guide in plates”. Message. How do companies that
don't trust each other keep one record? Each keeps its own copy, all check the same list,
and one rule says whose signatures make a change count. The software is the quick part. What
holds the record up is the rule, and the rule is people agreeing.

[`fabric/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/fabric/STORYBOARD.md) · code · 16615 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`fabric/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/fabric/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`fabric/meta.json`](https://github.com/quirq-ai/project-films/blob/main/fabric/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`fabric/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/fabric/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`fabric/package.json`](https://github.com/quirq-ai/project-films/blob/main/fabric/package.json) · code · 781 bytes

_Generated 2026-12-20 11:20 UTC from `main`._

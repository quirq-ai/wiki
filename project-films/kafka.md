<!-- quirq-wiki-generated repo=project-films dir=kafka -->

# project-films / kafka

Source: [kafka](https://github.com/quirq-ai/project-films/tree/main/kafka) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`kafka/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/kafka/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`kafka/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/kafka/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. One film of the writings batch: one film for each topic of
github.com/sharmasuraj0123/writings. It tells the main idea of the five-part series "Kafka,
taken apart" to someone who will not read the articles. It plays on qtube and on YouTube.

[`kafka/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/kafka/BRIEF.md) · code · 4327 bytes

### FACTS.md

Markdown page “Facts”. Checked 16 Dec 2026. Article paths are in the clone at
sharmasuraj0123/writings@ad5445e (.src/writings/kafka/). The articles read Apache Kafka
4.4.0 (1156b275), which is still the newest release (22 Oct 2026,
kafka.apache.org/community/downloads; no 4.4.1 or 4.5.0 tag exists).

[`kafka/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/kafka/FACTS.md) · code · 8602 bytes

### PUBLISH.md

Markdown document `PUBLISH.md`. title: How Kafka works: what it promises when it has your
message description: Kafka says it has your message. This film follows one message into
Kafka's list, across three machines and out to a reader, and shows what that answer
promises: enough machines are holding it in memory, not that it is on a disk, and not that
anyone has read it.

[`kafka/PUBLISH.md`](https://github.com/quirq-ai/project-films/blob/main/kafka/PUBLISH.md) · code · 547 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`kafka/README.md`](https://github.com/quirq-ai/project-films/blob/main/kafka/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “Kafka · A field guide in plates”. Message. Kafka says it has your message;
what did it just promise? Not that it is saved on a disk, and not that anyone has read it.
It means that enough machines are holding it in memory. Everything follows from a list that
you can only add to: one number says how far a copy has got, so asking for the next message
is also a receipt, and a reader's place is one more message in another list.

[`kafka/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/kafka/STORYBOARD.md) · code · 15894 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`kafka/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/kafka/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`kafka/meta.json`](https://github.com/quirq-ai/project-films/blob/main/kafka/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`kafka/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/kafka/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`kafka/package.json`](https://github.com/quirq-ai/project-films/blob/main/kafka/package.json) · code · 781 bytes

_Generated 2026-12-25 12:45 UTC from `main`._

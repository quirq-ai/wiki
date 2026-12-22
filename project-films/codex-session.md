<!-- quirq-wiki-generated repo=project-films dir=codex-session -->

# project-films / codex-session

Source: [codex-session](https://github.com/quirq-ai/project-films/tree/main/codex-session) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`codex-session/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/codex-session/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`codex-session/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/codex-session/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. One film for the writings topic "A Codex session" (two articles:
"Anatomy of a Codex session" and a field dictionary of the desktop app's state file): what a
conversation with Codex is made of, told through one message that is taken back. It has to
stand on its own for someone who will never read the articles. It plays on qtube and on
YouTube.

[`codex-session/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/codex-session/BRIEF.md) · code · 7627 bytes

### FACTS.md

Markdown page “Facts”. Checked 16 Dec 2026. The articles are in the clone at
.src/writings/codex-session/. The first, "Anatomy of a Codex session" (25 Sep 2026), read
Codex 0.155.0-alpha.2.6. The second (3 Oct 2026) is a field dictionary of the desktop app's
own state file, which is not the conversation.

[`codex-session/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/codex-session/FACTS.md) · code · 13707 bytes

### PUBLISH.md

Markdown document `PUBLISH.md`. title: A Codex session: what happens when you take a message
back description: You ask Codex for one small change, it changes too much, and you take the
message back. What goes back? This film opens up one Codex session, a thread of turns made
of items in a file on your own disk, and shows why taking a message back changes what Codex
knows, but not what it did to your files. tags: codex, codex session, openai codex.

[`codex-session/PUBLISH.md`](https://github.com/quirq-ai/project-films/blob/main/codex-session/PUBLISH.md) · code · 491 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`codex-session/README.md`](https://github.com/quirq-ai/project-films/blob/main/codex-session/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “A Codex session · A field guide in plates”. Message. You ask Codex for one
small change, and it changes too much. So you take the message back. What goes back? What
Codex knows, and not what it did. The conversation is a file of Codex's own, a thread made
of turns, made of items, and only that thread goes back. The work stays, and a helper that
has forgotten it did something will do it again.

[`codex-session/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/codex-session/STORYBOARD.md) · code · 17232 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`codex-session/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/codex-session/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`codex-session/meta.json`](https://github.com/quirq-ai/project-films/blob/main/codex-session/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`codex-session/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/codex-session/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`codex-session/package.json`](https://github.com/quirq-ai/project-films/blob/main/codex-session/package.json) · code · 781 bytes

_Generated 2026-12-22 13:04 UTC from `main`._

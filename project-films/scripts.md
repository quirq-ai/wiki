<!-- quirq-wiki-generated repo=project-films dir=scripts -->

# project-films / scripts

Source: [scripts](https://github.com/quirq-ai/project-films/tree/main/scripts) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### new-film.mjs

Sets up one film folder from the explainer-film skill's template: node scripts/new-film.mjs
<id> Copies the template into <id>/ (never over an existing folder), switches it to the
paper look, names the HUD line and the delivered files after the project, installs the
engine, and shallow-clones the project's repo (read only, gitignored) into <id>/.src/<repo>.

[`scripts/new-film.mjs`](https://github.com/quirq-ai/project-films/blob/main/scripts/new-film.mjs) · code · 2737 bytes

### shoot.mjs

Captures real screens of a live app that needs the GPU, real time or a few interactions
(WebGL, WebGPU, canvas, Godot web exports, a "Begin" button), which scripts/capture.mjs
cannot do: it turns the GPU off and runs on virtual time.

[`scripts/shoot.mjs`](https://github.com/quirq-ai/project-films/blob/main/scripts/shoot.mjs) · code · 6503 bytes

### verify.sh

The lead's check of a finished film: delivered files, lengths, loudness, dashes in the
film's own files, the hearing check and the frame table. Shebang `#!/usr/bin/env bash`.

[`scripts/verify.sh`](https://github.com/quirq-ai/project-films/blob/main/scripts/verify.sh) · code · 2073 bytes

### watch.html

HTML document `watch.html` titled “Project films”. Project films.

[`scripts/watch.html`](https://github.com/quirq-ai/project-films/blob/main/scripts/watch.html) · code · 15257 bytes

### watch.mjs

A local screening room for the project films. node scripts/watch.mjs [port] (default port
8739) Serves out/<id>/ with byte ranges (so seeking works in every browser) and a page,
built from scripts/watch.html, that plays every film in the portfolio's order. Listens on
127.0.0.1 only.

[`scripts/watch.mjs`](https://github.com/quirq-ai/project-films/blob/main/scripts/watch.mjs) · code · 6764 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

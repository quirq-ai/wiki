<!-- quirq-wiki-generated repo=project-films dir=scripts -->

# project-films / scripts

Source: [scripts](https://github.com/quirq-ai/project-films/tree/main/scripts) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### flashes.py

Find flashes in a finished film: a picture that jumps for one frame and jumps back.
Functions: `tiles`, `flashes`.

[`scripts/flashes.py`](https://github.com/quirq-ai/project-films/blob/main/scripts/flashes.py) · code · 2041 bytes

### new-film.mjs

Sets up one film folder from the explainer-film skill's template: node scripts/new-film.mjs
<id> Copies the template into <id>/ (never over an existing folder), switches it to the
paper look, names the HUD line and the delivered files after the project, installs the
engine, and shallow-clones the project's repo (read only, gitignored) into <id>/.src/<repo>.
The writings films share one clone, .sources/writings, linked as <id>/.src/writings.

[`scripts/new-film.mjs`](https://github.com/quirq-ai/project-films/blob/main/scripts/new-film.mjs) · code · 3901 bytes

### render.sh

Renders one finished film, in a queue, so that films made side by side share this Mac
Shebang `#!/usr/bin/env bash`. Functions: `take`, `fail`.

[`scripts/render.sh`](https://github.com/quirq-ai/project-films/blob/main/scripts/render.sh) · code · 2223 bytes

### scene-lint.mjs

What breaks a film's timeline without saying so: a word that is not in the line, or an id
that is not in the scene. One miss stops the runtime, and every scene then shows at once.
node scripts/scene-lint.mjs <film id> (from project-films) For every scene it checks w("x",
n), k.word(seg, "x", n) and ctx.word("x", n) against the recorded words
(assets/audio/vo/meta.json), and $("#sNN-...") against the ids in its html.

[`scripts/scene-lint.mjs`](https://github.com/quirq-ai/project-films/blob/main/scripts/scene-lint.mjs) · code · 3004 bytes

### shoot.mjs

Captures real screens of a live app that needs the GPU, real time or a few interactions
(WebGL, WebGPU, canvas, Godot web exports, a "Begin" button), which scripts/capture.mjs
cannot do: it turns the GPU off and runs on virtual time.

[`scripts/shoot.mjs`](https://github.com/quirq-ai/project-films/blob/main/scripts/shoot.mjs) · code · 6503 bytes

### sounds.mjs

Does the voice say the right one of two sounds? "Read" can be reed or red, "close" can be
near or shut, "uses" can be a noun. The hearing check cannot tell: it writes both the same
way. This lists every sentence with such a word, with the sounds the voice was given, so the
wrong one can be seen.

[`scripts/sounds.mjs`](https://github.com/quirq-ai/project-films/blob/main/scripts/sounds.mjs) · code · 4163 bytes

### text-times.mjs

Is every piece of text up long enough to read? Opens a copy of the built film, steps through
it and lists the text that is readable (opacity 0.6 or more) for under LIMIT seconds. node
scripts/text-times.mjs <film id> [limit = 2] (from project-films, after src/film.mjs) Only
text with a word in it is listed, not lone numbers or bytes. Nothing in the film is changed.
Text that moves on to another place may be listed too, and is fine.

[`scripts/text-times.mjs`](https://github.com/quirq-ai/project-films/blob/main/scripts/text-times.mjs) · code · 4914 bytes

### verify.sh

The lead's check of a finished film: delivered files, lengths, loudness, dashes in the
film's own files, the hearing check and the frame table. Shebang `#!/usr/bin/env bash`.

[`scripts/verify.sh`](https://github.com/quirq-ai/project-films/blob/main/scripts/verify.sh) · code · 2371 bytes

### watch.html

HTML document `watch.html` titled “Project films”. Project films.

[`scripts/watch.html`](https://github.com/quirq-ai/project-films/blob/main/scripts/watch.html) · code · 15257 bytes

### watch.mjs

A local screening room for the project films. node scripts/watch.mjs [port] (default port
8739) Serves out/<id>/ with byte ranges (so seeking works in every browser) and a page,
built from scripts/watch.html, that plays every film in the portfolio's order. Listens on
127.0.0.1 only.

[`scripts/watch.mjs`](https://github.com/quirq-ai/project-films/blob/main/scripts/watch.mjs) · code · 6764 bytes

### youtube.mjs

Writes what YouTube asks for when a film is uploaded, from the film's own files: node
scripts/youtube.mjs [id ...] (no ids: every film of writings.json that has been rendered)
out/<id>/youtube.txt holds the title, the description with its links and chapters, and the
tags. Chapters are the frame names of src/film.mjs.

[`scripts/youtube.mjs`](https://github.com/quirq-ai/project-films/blob/main/scripts/youtube.mjs) · code · 4408 bytes

_Generated 2026-12-22 13:04 UTC from `main`._

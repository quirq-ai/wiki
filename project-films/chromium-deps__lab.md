<!-- quirq-wiki-generated repo=project-films dir=chromium-deps/lab -->

# project-films / chromium-deps/lab

Source: [chromium-deps/lab](https://github.com/quirq-ai/project-films/tree/main/chromium-deps/lab) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### credits.mjs

How many outside projects does the Chrome on this Mac credit? It has a page for that: type
chrome://credits in the address bar. This opens it in a throwaway profile, with no network,
counts the entries, and closes only the program it started. node credits.mjs <path to
Chrome> <scratch folder>.

[`chromium-deps/lab/credits.mjs`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/lab/credits.mjs) · code · 1814 bytes

### out.txt

Txt file `out.txt`. == 1. How many projects is the Chrome on this Mac built from?
Chrome/159.0.8154.59 on this Mac, chrome://credits: 471 entries, 463 different names among
them: ANGLE, ffmpeg, harfbuzz, PDFium, Skia, sqlite, V8 JavaScript Engine, WebRTC.

[`chromium-deps/lab/out.txt`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/lab/out.txt) · code · 2035 bytes

### records.py

Reads Chromium's public records for the film's example and prints the numbers it uses.
Functions: `get`, `logs`, `read`.

[`chromium-deps/lab/records.py`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/lab/records.py) · code · 7417 bytes

### records.txt

Txt file `records.txt`. Chromium's public records, read 16 Dec 2026.

[`chromium-deps/lab/records.txt`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/lab/records.txt) · code · 3134 bytes

### run.sh

Everything in this film that was run on this Mac. Scratch folder, scratch HOME, made-up
data, pinned dates. Output goes to out.txt. records.py is separate: it reads Chromium's
public records over the network and takes a few minutes. Shebang `#!/bin/bash`. Fails fast
(`set -e`).

[`chromium-deps/lab/run.sh`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/lab/run.sh) · code · 610 bytes

### shelf.py

A toy browser, to test the film's idea on this Mac. Functions: `run`, `write_project`,
`commit`, `write_list`, `sync`, `label`, `build`, `say`.

[`chromium-deps/lab/shelf.py`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/lab/shelf.py) · code · 7239 bytes

_Generated 2026-12-20 11:20 UTC from `main`._

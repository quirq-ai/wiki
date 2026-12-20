<!-- quirq-wiki-generated repo=project-films dir=codex-session/lab -->

# project-films / codex-session/lab

Source: [codex-session/lab](https://github.com/quirq-ai/project-films/tree/main/codex-session/lab) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### lock.sb

Sb file `lock.sb`. (version 1) ; Everything in this lab runs in here: no network but this
Mac's own loopback, no keychain, no file ; under /Users but the scratch folder and the
installed program itself, no writing outside the scratch ; folder. (The Harness film's lock,
with sockets allowed inside the scratch folder.) (allow default) (deny network*) (allow
network* (local ip "localhost:*") (remote ip "localhost:*")) (allow network* (loc.

[`codex-session/lab/lock.sb`](https://github.com/quirq-ai/project-films/blob/main/codex-session/lab/lock.sb) · code · 936 bytes

### mock.py

A stand-in model for the day at the lake. Classes: `H`. Functions: `words`, `told`, `later`,
`think`.

[`codex-session/lab/mock.py`](https://github.com/quirq-ai/project-films/blob/main/codex-session/lab/mock.py) · code · 5181 bytes

### out-0.160.1.txt

Txt file `out-0.160.1.txt`. === A. take the message back codex-cli 0.160.1 the plan
breakfast 8:00, swim 10:00, lunch 12:00 you type Write a packing list for the lake: towel,
hat, water. it says Done. The packing list is in bag.txt. the plan breakfast 8:00, swim
10:00, lunch 12:00 notes 3 on the disk you type Move it an hour later. it says Done.
Breakfast 9:00, swim 11:00, lunch 1:00.

[`codex-session/lab/out-0.160.1.txt`](https://github.com/quirq-ai/project-films/blob/main/codex-session/lab/out-0.160.1.txt) · code · 4450 bytes

### out.txt

Txt file `out.txt`. === A. take the message back codex-cli 0.177.4 the plan breakfast 8:00,
swim 10:00, lunch 12:00 you type Write a packing list for the lake: towel, hat, water. it
says Done. The packing list is in bag.txt. the plan breakfast 8:00, swim 10:00, lunch 12:00
notes 3 on the disk you type Move it an hour later. it says Done. Breakfast 9:00, swim
11:00, lunch 1:00. the plan breakfast 9:00, swim 11:00, lunch 1:00 notes 7 on t.

[`codex-session/lab/out.txt`](https://github.com/quirq-ai/project-films/blob/main/codex-session/lab/out.txt) · code · 4450 bytes

### run.py

The Codex film's lab: a day at the lake, its plan in a file, the real Codex window, a stand-
in model. Classes: `Day`. Functions: `read`, `yes`, `size`, `rows`, `turns`, `slips`, `a`,
`b`.

[`codex-session/lab/run.py`](https://github.com/quirq-ai/project-films/blob/main/codex-session/lab/run.py) · code · 12682 bytes

### run.sh

The Codex film's lab. Codex itself runs, but only inside lock.sb: no network but this Mac's
own loopback, no keychain, no personal files, a scratch home folder and a made-up key,
against a stand-in model on this Mac (mock.py). Nothing is installed, nothing is left
running. Shebang `#!/usr/bin/env bash`. Fails fast (`set -e`).

[`codex-session/lab/run.sh`](https://github.com/quirq-ai/project-films/blob/main/codex-session/lab/run.sh) · code · 725 bytes

### window.py

A terminal window for the lab: it opens the real Codex in one, types, presses keys, reads
the screen. Classes: `Screen`, `Window`.

[`codex-session/lab/window.py`](https://github.com/quirq-ai/project-films/blob/main/codex-session/lab/window.py) · code · 7217 bytes

_Generated 2026-12-20 11:20 UTC from `main`._

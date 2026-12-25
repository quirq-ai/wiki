<!-- quirq-wiki-generated repo=project-films dir=agent-control-plane/lab -->

# project-films / agent-control-plane/lab

Source: [agent-control-plane/lab](https://github.com/quirq-ai/project-films/tree/main/agent-control-plane/lab) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### app.py

The app's side of the film's lab: one question, the same address, one agent after another.
Functions: `call`, `listen`, `texts`, `doors`.

[`agent-control-plane/lab/app.py`](https://github.com/quirq-ai/project-films/blob/main/agent-control-plane/lab/app.py) · code · 3525 bytes

### count.py

Counts a copy of xo-space the way its own check sorts it (tests/test_modularity.py): an
agent's two folders are its own, tests are tests, and every other Python file is the core.
Functions: `knocks`, `code`.

[`agent-control-plane/lab/count.py`](https://github.com/quirq-ai/project-films/blob/main/agent-control-plane/lab/count.py) · code · 4219 bytes

### knocks.py

Starts xo-space's server.py unchanged, and writes down every time its core goes to the door.
Functions: `noted`.

[`agent-control-plane/lab/knocks.py`](https://github.com/quirq-ai/project-films/blob/main/agent-control-plane/lab/knocks.py) · code · 1078 bytes

### lines.py

Prints, for each agent, how the question was handed to it and how the answer came back, from
the copies the tap and the stand-ins kept.

[`agent-control-plane/lab/lines.py`](https://github.com/quirq-ai/project-films/blob/main/agent-control-plane/lab/lines.py) · code · 1816 bytes

### lock.sb

Sb file `lock.sb`. (version 1) ; Everything in this lab runs in here: no network but this
Mac's own loopback, no keychain, no ; file of the person's but the two installed programs
themselves, no writing outside the scratch folder. (allow default) (deny network*) (allow
network* (local ip "localhost:*") (remote ip "localhost:*")) (allow network* (local unix-
socket (subpath (param "SCRATCH"))) (remote unix-socket (subpath (param "SCRATCH.

[`agent-control-plane/lab/lock.sb`](https://github.com/quirq-ai/project-films/blob/main/agent-control-plane/lab/lock.sb) · code · 873 bytes

### out.txt

Txt file `out.txt`. === 1. xo-space v2.3.0, sorted the way its own check sorts it core 489
files, 109,059 lines the door services/cowork_agent/adapters/loader.py, 106 lines, 41 of
them code; the core goes to it in 54 places in 31 files translators 163 files, 30,561 lines,
for 7 agents antigravity 7,235 lines in 38 files card 49 lines, starts agy codex 7,051 lines
in 32 files card 47 lines, starts codex claude_code 6,073 lines in 32 file.

[`agent-control-plane/lab/out.txt`](https://github.com/quirq-ai/project-films/blob/main/agent-control-plane/lab/out.txt) · code · 7300 bytes

### run.sh

The "One door, four agents" lab: a copy of xo-space 2.3.0 on this Mac, one question, five
agents. Shebang `#!/usr/bin/env bash`. Functions: `say`, `quiet`, `G`, `tap`, `locked`,
`stop`, `wait_for`, `start`, `ask`, `allow`, and 3 more. Fails fast (`set -e`).

[`agent-control-plane/lab/run.sh`](https://github.com/quirq-ai/project-films/blob/main/agent-control-plane/lab/run.sh) · code · 6613 bytes

### standins.py

The other ends of the film's lab: three small servers on this Mac's loopback, none of which
thinks. Classes: `Base`, `Model`, `Gateway`, `Hermes`, `OpenClaw`.

[`agent-control-plane/lab/standins.py`](https://github.com/quirq-ai/project-films/blob/main/agent-control-plane/lab/standins.py) · code · 5927 bytes

### tap.py

Stands in front of a real program and copies every line in and out of it. Functions: `copy`,
`inward`.

[`agent-control-plane/lab/tap.py`](https://github.com/quirq-ai/project-films/blob/main/agent-control-plane/lab/tap.py) · code · 895 bytes

_Generated 2026-12-25 12:45 UTC from `main`._

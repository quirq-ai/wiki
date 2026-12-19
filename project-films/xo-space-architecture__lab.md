<!-- quirq-wiki-generated repo=project-films dir=xo-space-architecture/lab -->

# project-films / xo-space-architecture/lab

Source: [xo-space-architecture/lab](https://github.com/quirq-ai/project-films/tree/main/xo-space-architecture/lab) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### again.sh

Steps 1, 2 and 4 of run.sh once more, for the pictures in frame 09: the page while the agent
is at work, with its list of open sessions unfolded, and then with one line written into the
notes by us. Shebang `#!/usr/bin/env bash`. Functions: `nap`, `quiet`, `locked`, `end`,
`take`. Fails fast (`set -e`).

[`xo-space-architecture/lab/again.sh`](https://github.com/quirq-ai/project-films/blob/main/xo-space-architecture/lab/again.sh) · code · 4456 bytes

### eye.py

The lab's own eye. It times the watcher by looking at the same files, far more often.
Functions: `beat`, `size`, `rows`, `here`.

[`xo-space-architecture/lab/eye.py`](https://github.com/quirq-ai/project-films/blob/main/xo-space-architecture/lab/eye.py) · code · 5566 bytes

### lock.sb

Sb file `lock.sb`. (version 1) ; Everything in this lab runs in here: no network but this
Mac's own loopback, no keychain, no file of ; the person's but the installed agent's own
program, and no writing outside the scratch folder. (allow default) (deny network*) (allow
network* (local ip "localhost:*") (remote ip "localhost:*")) (allow network* (local unix-
socket (subpath (param "SCRATCH"))) (remote unix-socket (subpath (param "SCRATCH.

[`xo-space-architecture/lab/lock.sb`](https://github.com/quirq-ai/project-films/blob/main/xo-space-architecture/lab/lock.sb) · code · 848 bytes

### out.txt

Txt file `out.txt`. === 1. nine folders are there; how soon is a new one written down? 20
empty folders: written down 0.18 to 1.18 s later, 0.56 s on average what it put inside tea-
shop: peers.json project.json todos.json workitems.json { "schema": 2, "pid":
"c8175264-9487-403d-b07c-8a964137b635", "name": "tea-shop", "owner_user_id": "local",
"created_at": "2026-12-16T04:25:45Z", "display_name": "tea-shop", "description": "" }.

[`xo-space-architecture/lab/out.txt`](https://github.com/quirq-ai/project-films/blob/main/xo-space-architecture/lab/out.txt) · code · 4399 bytes

### run.sh

The "A small operating system" lab: XO Space 2.3.0 on this Mac, and an agent nobody tells it
about. Shebang `#!/usr/bin/env bash`. Functions: `say`, `busy`, `quiet`, `nap`, `eye`,
`shot`, `locked`, `end`, `stop`, `start`, and 5 more. Fails fast (`set -e`).

[`xo-space-architecture/lab/run.sh`](https://github.com/quirq-ai/project-films/blob/main/xo-space-architecture/lab/run.sh) · code · 8238 bytes

### standin.py

Stands in for the model behind the agent. Classes: `Model`. Functions: `plan`.

[`xo-space-architecture/lab/standin.py`](https://github.com/quirq-ai/project-films/blob/main/xo-space-architecture/lab/standin.py) · code · 5803 bytes

_Generated 2026-12-19 11:08 UTC from `main`._

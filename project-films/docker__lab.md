<!-- quirq-wiki-generated repo=project-films dir=docker/lab -->

# project-films / docker/lab

Source: [docker/lab](https://github.com/quirq-ai/project-films/tree/main/docker/lab) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### eye.pl

Pl file `eye.pl`. The Docker film's lab, the eye inside Docker's Linux. It runs in a
container of its own that shares the machine's process list (--pid=host) and may look at
other processes (SYS_PTRACE). It reads /proc as fast as it can and follows only what
dockerd, containerd and their children start while it watches. It writes nothing and signals
nothing. ping its clock go [pid ...] start watching (and follow these too) stop end it.

[`docker/lab/eye.pl`](https://github.com/quirq-ai/project-films/blob/main/docker/lab/eye.pl) · code · 5316 bytes

### out.txt

Txt file `out.txt`. == 0.

[`docker/lab/out.txt`](https://github.com/quirq-ai/project-films/blob/main/docker/lab/out.txt) · code · 10465 bytes

### run.sh

The Docker film's lab: every name, number and time the film shows comes from this run. It
needs a Docker engine that is already running, and three public images that are already
here. It pulls nothing, changes nothing of anyone else's, and removes every container it
starts. bash lab/run.sh > lab/out.txt Shebang `#!/usr/bin/env bash`. Functions: `ask`,
`idle`. Fails fast (`set -e`).

[`docker/lab/run.sh`](https://github.com/quirq-ai/project-films/blob/main/docker/lab/run.sh) · code · 3765 bytes

### trace.py

The Docker film's lab: docker run -it alpine sh, typed into a real shell in a real terminal,
from Enter to exit. Classes: `Terminal`. Functions: `quiet`, `note`, `serve`, `pump`, `say`,
`line`, `rest`, `clock`, and 5 more.

[`docker/lab/trace.py`](https://github.com/quirq-ai/project-films/blob/main/docker/lab/trace.py) · code · 11022 bytes

_Generated 2026-12-26 12:01 UTC from `main`._

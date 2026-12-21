<!-- quirq-wiki-generated repo=project-films dir=liveblocks-for-xo-space/lab -->

# project-films / liveblocks-for-xo-space/lab

Source: [liveblocks-for-xo-space/lab](https://github.com/quirq-ai/project-films/tree/main/liveblocks-for-xo-space/lab) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### act.py

Plays the scenes of the lab and counts. act.py Functions: `call`, `the_list`, `poster`,
`heard`, `board`, `wait`, `count`, `show`, and 3 more.

[`liveblocks-for-xo-space/lab/act.py`](https://github.com/quirq-ai/project-films/blob/main/liveblocks-for-xo-space/lab/act.py) · code · 7608 bytes

### agent.py

Stands in for an agent. It thinks nothing, but it treats the list as XO Space tells agents
to: it asks XO Space for the list, and asks XO Space to change it. Functions: `call`, `say`.

[`liveblocks-for-xo-space/lab/agent.py`](https://github.com/quirq-ai/project-films/blob/main/liveblocks-for-xo-space/lab/agent.py) · code · 1665 bytes

### lock.sb

Sb file `lock.sb`. (version 1) ; XO Space, the room and everything that stands in for people
and agents run in here: no network but ; this Mac's own loopback, no keychain, no file of
the person's, no writing outside the scratch folder. (allow default) (deny network*) (allow
network* (local ip "localhost:*") (remote ip "localhost:*")) (allow network* (local unix-
socket (subpath (param "SCRATCH"))) (remote unix-socket (subpath (param "SC.

[`liveblocks-for-xo-space/lab/lock.sb`](https://github.com/quirq-ai/project-films/blob/main/liveblocks-for-xo-space/lab/lock.sb) · code · 825 bytes

### mirror.py

XO Space's side of the plan. It reads the list and tells the room; it never asks the room
what is true. Functions: `call`, `jobs`, `difference`.

[`liveblocks-for-xo-space/lab/mirror.py`](https://github.com/quirq-ai/project-films/blob/main/liveblocks-for-xo-space/lab/mirror.py) · code · 2050 bytes

### out.txt

Txt file `out.txt`. XO Space v2.3.0 on macOS 15.4.1, 2026-12-16; this Mac was busy with
other work: load 57.63 30.01 22.41, 16 cores.

[`liveblocks-for-xo-space/lab/out.txt`](https://github.com/quirq-ai/project-films/blob/main/liveblocks-for-xo-space/lab/out.txt) · code · 4446 bytes

### room.py

A very small room of our own, to try the plan with. HTTP routes: `WEBSOCKET /room`, `PATCH
/room/board`, `POST /room/notes`, `GET /room`. Functions: `tell`, `sit`, `write`, `note`,
`look`. Built with FastAPI.

[`liveblocks-for-xo-space/lab/room.py`](https://github.com/quirq-ai/project-films/blob/main/liveblocks-for-xo-space/lab/room.py) · code · 1821 bytes

### run.sh

The "One live room" lab: one list of jobs, two screens, and a small room with ten seats.
Shebang `#!/usr/bin/env bash`. Functions: `say`, `quiet`, `nap`, `port`, `locked`, `bg`,
`end`, `act`. Fails fast (`set -e`).

[`liveblocks-for-xo-space/lab/run.sh`](https://github.com/quirq-ai/project-films/blob/main/liveblocks-for-xo-space/lab/run.sh) · code · 4829 bytes

### screens.mjs

Two real pages of XO Space, opened at different moments. How long until each shows a
finished job? node screens.mjs <xo-space port> <tries> [folder for pictures] Two windows of
headless Chrome stand in for two people: Nina's is a laptop's size, Tom's a phone's. The
page is XO Space's own Activity page, untouched. This script only opens it, picks the
project, and looks.

[`liveblocks-for-xo-space/lab/screens.mjs`](https://github.com/quirq-ai/project-films/blob/main/liveblocks-for-xo-space/lab/screens.mjs) · code · 5307 bytes

### seat.py

One seat in the room. It writes down what it is told, and when. Functions: `sit`.

[`liveblocks-for-xo-space/lab/seat.py`](https://github.com/quirq-ai/project-films/blob/main/liveblocks-for-xo-space/lab/seat.py) · code · 676 bytes

_Generated 2026-12-21 13:40 UTC from `main`._

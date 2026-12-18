<!-- quirq-wiki-generated repo=project-films dir=game-timers/lab -->

# project-films / game-timers/lab

Source: [game-timers/lab](https://github.com/quirq-ai/project-films/tree/main/game-timers/lab) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### alarm.py

A third way, the one an engineer would ask about: no counting, but one alarm for each
castle. Runnable as a script via `if __name__ == '__main__'`. Functions: `main`.

[`game-timers/lab/alarm.py`](https://github.com/quirq-ai/project-films/blob/main/game-timers/lab/alarm.py) · code · 2664 bytes

### castle.py

A made-up game server, small enough to read. Runnable as a script via `if __name__ ==
'__main__'`. Classes: `ByNumber`, `ByCount`. Functions: `offset`, `now`, `clock`, `span`,
`main`.

[`game-timers/lab/castle.py`](https://github.com/quirq-ai/project-films/blob/main/game-timers/lab/castle.py) · code · 4835 bytes

### day.sh

Two small game servers with the same seven castles. Both are tapped, both are stopped, and
both are started again eight hours later. Used by run.sh (the clock moved on while they are
off) and by real.sh (the eight hours really pass). Shebang `#!/bin/bash`. Functions:
`start`, `stop`, `ask`, `sum`.

[`game-timers/lab/day.sh`](https://github.com/quirq-ai/project-films/blob/main/game-timers/lab/day.sh) · code · 2890 bytes

### many.py

How long does it take to count one second, when there are many castles? Runnable as a script
via `if __name__ == '__main__'`. Functions: `best`, `main`.

[`game-timers/lab/many.py`](https://github.com/quirq-ai/project-films/blob/main/game-timers/lab/many.py) · code · 2125 bytes

### out.txt

Txt file `out.txt`. A made-up game server, two ways to keep one timer Python 3.9.6, SQLite
3.43.2, Apple M4 Max, macOS 15.4.1, 16 Dec 2026.

[`game-timers/lab/out.txt`](https://github.com/quirq-ai/project-films/blob/main/game-timers/lab/out.txt) · code · 3727 bytes

### phone.py

A stand-in for the player's phone. At the tap the game hands it the same number that is on
the castle's row.

[`game-timers/lab/phone.py`](https://github.com/quirq-ai/project-films/blob/main/game-timers/lab/phone.py) · code · 832 bytes

### real.sh

The eight hours for real, on 16 December 2026: 09:00:00 to 17:00:00 by the castle's clock
(UTC+2). Nothing is moved, and nothing of ours runs in between. Shebang `#!/bin/bash`.
Functions: `stamp`, `until_second`, `servers`.

[`game-timers/lab/real.sh`](https://github.com/quirq-ai/project-films/blob/main/game-timers/lab/real.sh) · code · 1939 bytes

### run.sh

The whole local run. Everything happens in a scratch folder on this Mac, with a scratch
HOME, on 127.0.0.1, with made-up castles. Writes out.txt next to this file, with local paths
cut. Shebang `#!/bin/bash`. Functions: `at`, `part`.

[`game-timers/lab/run.sh`](https://github.com/quirq-ai/project-films/blob/main/game-timers/lab/run.sh) · code · 2354 bytes

### work.py

How much work one castle is, for its database: every step SQLite takes and every look at the
row. Runnable as a script via `if __name__ == '__main__'`. Functions: `measure`.

[`game-timers/lab/work.py`](https://github.com/quirq-ai/project-films/blob/main/game-timers/lab/work.py) · code · 2000 bytes

_Generated 2026-12-18 11:42 UTC from `main`._

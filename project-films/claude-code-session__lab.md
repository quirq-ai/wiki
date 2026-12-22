<!-- quirq-wiki-generated repo=project-films dir=claude-code-session/lab -->

# project-films / claude-code-session/lab

Source: [claude-code-session/lab](https://github.com/quirq-ai/project-films/tree/main/claude-code-session/lab) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### lock.sb

Sb file `lock.sb`. (version 1) ; The real Claude Code runs in here: no network but this
Mac's own loopback, no keychain, no file ; of the person's but the program itself, and no
writing outside the scratch folder. ; (The same lock as the harnesses film's lab.) (allow
default) (deny network*) (allow network* (local ip "localhost:*") (remote ip "localhost:*"))
(allow network* (subpath (param "SCRATCH"))) (deny mach-lookup (global-name "c.

[`claude-code-session/lab/lock.sb`](https://github.com/quirq-ai/project-films/blob/main/claude-code-session/lab/lock.sb) · code · 809 bytes

### mock.py

A stand-in model for the film's lab. It thinks nothing. Classes: `H`, `S`. Functions:
`blocks`, `clean`, `said`, `answer`, `log`.

[`claude-code-session/lab/mock.py`](https://github.com/quirq-ai/project-films/blob/main/claude-code-session/lab/mock.py) · code · 7247 bytes

### out-2.1.314.txt

Txt file `out-2.1.314.txt`. A Claude Code session, the lab. 2.1.314 (Claude Code), macOS
15.4.1, a stand-in model.

[`claude-code-session/lab/out-2.1.314.txt`](https://github.com/quirq-ai/project-films/blob/main/claude-code-session/lab/out-2.1.314.txt) · code · 6458 bytes

### out.txt

Txt file `out.txt`. A Claude Code session, the lab. 2.1.345 (Claude Code), macOS 15.4.1, a
stand-in model.

[`claude-code-session/lab/out.txt`](https://github.com/quirq-ai/project-films/blob/main/claude-code-session/lab/out.txt) · code · 6456 bytes

### run.py

A Claude Code session: the film's lab. One made-up talk is started, cut off, gone back to,
moved, opened twice and copied, with the real Claude Code and a stand-in model on this Mac.
Functions: `cut`, `out`, `head`, `rows`, `talks`, `name`, `mark`, `running`, and 9 more.

[`claude-code-session/lab/run.py`](https://github.com/quirq-ai/project-films/blob/main/claude-code-session/lab/run.py) · code · 14175 bytes

### run.sh

A Claude Code session: the film's lab (see run.py). The real Claude Code already on this
Mac, inside a lock (lock.sb): no network but loopback, no keychain, none of the person's
files, a scratch HOME, a made-up key, and a stand-in model (mock.py). Nothing here signs in
or reaches a server. Shebang `#!/usr/bin/env bash`. Fails fast (`set -e`).

[`claude-code-session/lab/run.sh`](https://github.com/quirq-ai/project-films/blob/main/claude-code-session/lab/run.sh) · code · 986 bytes

### sweep.py

Thirty days, the slow half of the lab (about eleven minutes; run.sh does the rest).
Functions: `ID`, `kept`, `names`.

[`claude-code-session/lab/sweep.py`](https://github.com/quirq-ai/project-films/blob/main/claude-code-session/lab/sweep.py) · code · 3021 bytes

### sweep.txt

Txt file `sweep.txt`. Thirty days, the slow half of the lab (sweep.py). macOS 15.4.1, a
stand-in model. The ages are made by changing the dates on the files.

[`claude-code-session/lab/sweep.txt`](https://github.com/quirq-ai/project-films/blob/main/claude-code-session/lab/sweep.txt) · code · 1122 bytes

### window.py

A terminal window for the lab: it opens Claude Code in one, types, reads the screen, and can
close. Classes: `Screen`, `Desk`, `Window`.

[`claude-code-session/lab/window.py`](https://github.com/quirq-ai/project-films/blob/main/claude-code-session/lab/window.py) · code · 8022 bytes

_Generated 2026-12-22 13:04 UTC from `main`._

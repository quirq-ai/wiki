<!-- quirq-wiki-generated repo=project-films dir=harnesses/lab -->

# project-films / harnesses/lab

Source: [harnesses/lab](https://github.com/quirq-ai/project-films/tree/main/harnesses/lab) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### lock.sb

Sb file `lock.sb`. (version 1) ; The two real agents run in here: no network but this Mac's
own loopback, no keychain, no file ; of the person's but the program itself, and no writing
outside the scratch folder.

[`harnesses/lab/lock.sb`](https://github.com/quirq-ai/project-films/blob/main/harnesses/lab/lock.sb) · code · 740 bytes

### mock.py

A stand-in model for the film's lab. It thinks nothing: whatever it is sent, it asks for the
same one-line change in hello.py, in the words of the harness that is asking, then says
DONE. Classes: `H`. Functions: `names`, `told`.

[`harnesses/lab/mock.py`](https://github.com/quirq-ai/project-films/blob/main/harnesses/lab/mock.py) · code · 7255 bytes

### out.txt

Txt file `out.txt`. === the job In hello.py, change greet so it returns an f-string. 52
bytes.

[`harnesses/lab/out.txt`](https://github.com/quirq-ai/project-films/blob/main/harnesses/lab/out.txt) · code · 3417 bytes

### run.sh

The Harness film's lab: one small folder, one job, a stand-in model on this Mac. 1 a harness
of 44 lines written for the film (tiny.py), with its gate shut, then open 2 the two real
agents already installed here, Claude Code and Codex, sent to the same stand-in from inside
a lock (lock.sb): no network but loopback, no keychain, no personal files, a scratch HOME
and a made-up key.

[`harnesses/lab/run.sh`](https://github.com/quirq-ai/project-films/blob/main/harnesses/lab/run.sh) · code · 4948 bytes

### tiny.py

A whole harness, kept small enough to read: it writes the letter, sends it, and decides what
happens to the answer. Functions: `tool`.

[`harnesses/lab/tiny.py`](https://github.com/quirq-ai/project-films/blob/main/harnesses/lab/tiny.py) · code · 2254 bytes

_Generated 2026-12-22 13:04 UTC from `main`._

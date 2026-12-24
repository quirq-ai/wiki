<!-- quirq-wiki-generated repo=project-films dir=perplexity-space/lab -->

# project-films / perplexity-space/lab

Source: [perplexity-space/lab](https://github.com/quirq-ai/project-films/tree/main/perplexity-space/lab) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### add.sh

Shell script `add.sh`.

[`perplexity-space/lab/add.sh`](https://github.com/quirq-ai/project-films/blob/main/perplexity-space/lab/add.sh) · code · 74 bytes

### control.py

A check on the wake: does the step of the inside clock grow with the time the computer is
gone?

[`perplexity-space/lab/control.py`](https://github.com/quirq-ai/project-films/blob/main/perplexity-space/lab/control.py) · code · 973 bytes

### control.txt

Txt file `control.txt`. gone for 1 s, 8 times: the inside clock moved 2.7 to 8.4 ms gone for
10 s, 8 times: the inside clock moved 3.7 to 8.6 ms gone for 60 s, 3 times: the inside clock
moved 4.3 to 6.2 ms gone for 200 s, 1 times: the inside clock moved 4.4 to 4.4 ms.

[`perplexity-space/lab/control.txt`](https://github.com/quirq-ai/project-films/blob/main/perplexity-space/lab/control.txt) · code · 248 bytes

### init

Extensionless file `init`. The first program inside the small computer. It opens two lines
to the outside: the console, where the agent's code runs, and a second one for looking
around.

[`perplexity-space/lab/init`](https://github.com/quirq-ai/project-films/blob/main/perplexity-space/lab/init) · other · 445 bytes

### out.txt

Txt file `out.txt`. == 0. What ran, and when 16 Dec 2026, 00:38 UTC QEMU emulator version
8.0.2, with Apple's hypervisor; a stand-in, not SPACE and not Firecracker disk:
alpine@sha256:be2656061b536c1883c4034790e21d0a09c5aaaf51968b89368a3c0371ea2c9a, Alpine
3.24.3 this Mac was 62% idle, and stayed shared with other work.

[`perplexity-space/lab/out.txt`](https://github.com/quirq-ai/project-films/blob/main/perplexity-space/lab/out.txt) · code · 1935 bytes

### run.sh

The Perplexity SPACE film's lab: a small virtual computer on this Mac, used, put to sleep in
a file, and woken. It is a stand-in. It is not SPACE, and it is not Firecracker, which needs
a Linux machine: it is QEMU with Apple's hypervisor, the Linux kernel that Docker Desktop
ships, and a disk made from the public alpine image. It downloads nothing, needs no account,
and only ever stops the computers it started. bash Shebang `#!/usr/bin/env bash`.

[`perplexity-space/lab/run.sh`](https://github.com/quirq-ai/project-films/blob/main/perplexity-space/lab/run.sh) · code · 3088 bytes

### story.py

One small computer, from asked-for to asleep to awake again. Runnable as a script via `if
__name__ == '__main__'`. Functions: `start`, `run_code`, `send`, `clock`, `at`, `alive`,
`day`, `wake`.

[`perplexity-space/lab/story.py`](https://github.com/quirq-ai/project-films/blob/main/perplexity-space/lab/story.py) · code · 4533 bytes

### vm.py

A small virtual computer on this Mac: start it, talk to it, put it to sleep in a file, wake
it. Classes: `Line`, `Computer`. Functions: `connect`, `new_disk`, `ms`, `size`.

[`perplexity-space/lab/vm.py`](https://github.com/quirq-ai/project-films/blob/main/perplexity-space/lab/vm.py) · code · 4870 bytes

_Generated 2026-12-24 12:53 UTC from `main`._

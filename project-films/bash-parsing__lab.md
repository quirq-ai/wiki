<!-- quirq-wiki-generated repo=project-films dir=bash-parsing/lab -->

# project-films / bash-parsing/lab

Source: [bash-parsing/lab](https://github.com/quirq-ai/project-films/tree/main/bash-parsing/lab) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### extra.sh

Three typed sessions the film shows beside run.sh's: cp given a dollar sign, the line
checked without running it, and one of the 10,000 names used as a value. bash lab/extra.sh >
lab/extra.txt Same rules: programs already on this Mac, a scratch folder, a scratch HOME,
made-up files. Shebang `#!/usr/bin/env bash`. Functions: `clean`, `fresh`, `type_in`. Fails
fast (`set -e`).

[`bash-parsing/lab/extra.sh`](https://github.com/quirq-ai/project-films/blob/main/bash-parsing/lab/extra.sh) · code · 2280 bytes

### extra.txt

Txt file `extra.txt`. == 1. cp given the dollar sign itself: single quotes stop bash from
filling it in $ file="my notes.txt" $ cp '$file' copy.txt cp: $file: No such file or
directory $ ls my notes.txt.

[`bash-parsing/lab/extra.txt`](https://github.com/quirq-ai/project-films/blob/main/bash-parsing/lab/extra.txt) · code · 1358 bytes

### hidden.sh

Runs the film's line once for each awkward name, in two ways, and counts. bash hidden.sh
(the bash that runs this is the one tested) First pass, as a value: the name sits in the
variable, and the line is the film's line, unchanged. Second pass, as text: the name is put
into the line itself, as if you had typed it there. A name that is typed in can leave files
behind, or a "boom &" that finishes late, so every name Functions: `unread`, `logs`.

[`bash-parsing/lab/hidden.sh`](https://github.com/quirq-ai/project-films/blob/main/bash-parsing/lab/hidden.sh) · code · 2818 bytes

### names.py

Python module `names.py`.

[`bash-parsing/lab/names.py`](https://github.com/quirq-ai/project-films/blob/main/bash-parsing/lab/names.py) · code · 1029 bytes

### out.txt

Txt file `out.txt`. == 0. What ran, and when 16 Dec 2026 macOS 15.4.1 GNU bash, version
3.2.57(1)-release (arm64-apple-darwin24) zsh 5.9 (arm64-apple-darwin24.0) the line is 47
characters long.

[`bash-parsing/lab/out.txt`](https://github.com/quirq-ai/project-films/blob/main/bash-parsing/lab/out.txt) · code · 6396 bytes

### run.sh

The Parsing bash film's lab: every line of output and every count the film shows comes from
here. bash lab/run.sh > lab/out.txt (about ten minutes, nearly all of it step 10) It uses
the shells that are on this Mac, in a scratch folder with a scratch HOME and a made-up file.
If a container engine is already running and already has Debian's image, the same steps run
there too, in a newer bash, with no network.

[`bash-parsing/lab/run.sh`](https://github.com/quirq-ai/project-films/blob/main/bash-parsing/lab/run.sh) · code · 7895 bytes

### small.sh

A few quick checks beside run.sh, for single claims the film makes. bash lab/small.sh >
lab/small.txt Same rules: programs already on this Mac, a scratch folder, a scratch HOME,
made-up files; and the same checks in newer versions if a container engine is running and
has the images. No network. Shebang `#!/usr/bin/env bash`. Functions: `fresh`. Fails fast
(`set -e`).

[`bash-parsing/lab/small.sh`](https://github.com/quirq-ai/project-films/blob/main/bash-parsing/lab/small.sh) · code · 4423 bytes

### small.txt

Txt file `small.txt`. == this Mac bash 3.2.57(1)-release -- A. the same line, with a name
that has no space in it saved 16 Dec notes.txt notes.txt -- B. a value is not read again: a
dollar sign in it stays a dollar sign, and quote marks in it are just characters [$HOME]
["a] [b"] -- C. a bare value with a * in it is matched with the names of files; a quoted one
is not bare: a.txt b.txt quoted: *.txt -- D. single quotes: nothing is filled.

[`bash-parsing/lab/small.txt`](https://github.com/quirq-ai/project-films/blob/main/bash-parsing/lab/small.txt) · code · 3442 bytes

### split.sh

Why only about half of the commands ran when their names were typed into the line. Run it
after run.sh: it takes run.sh's marks (typed.txt) and asks bash, with -n, which of the
10,000 typed lines it can read to the end. Nothing is run here. bash lab/split.sh >
lab/split.txt Shebang `#!/usr/bin/env bash`. Fails fast (`set -e`).

[`bash-parsing/lab/split.sh`](https://github.com/quirq-ai/project-films/blob/main/bash-parsing/lab/split.sh) · code · 1348 bytes

### split.txt

Txt file `split.txt`. 10000 names typed into the line, version 3.2.57(1)-release
(arm64-apple-darwin24) the hidden command ran: 5110 (233 of them on lines bash could not
read to the end) it did not run: 4890 bash could not read the line: 3506 it could, but the
command sat inside quote marks, or behind one that failed: 1384.

[`bash-parsing/lab/split.txt`](https://github.com/quirq-ai/project-films/blob/main/bash-parsing/lab/split.txt) · code · 345 bytes

### type.py

Python module `type.py`. Functions: `read`.

[`bash-parsing/lab/type.py`](https://github.com/quirq-ai/project-films/blob/main/bash-parsing/lab/type.py) · code · 1505 bytes

### typed.txt

Txt file `typed.txt`. 0000111101110100010000011000001111101101000100000101001110010011000010
000001111000111111101000000000 1011100111001000000010001001111001111011100001101000010011110
001110111000100100000101101000000011100 0000101000001011000011010001000010011000100110101001
011100101001111101100011011000101011110111001101 1010001100101110100011100100100000010010010
101111100110011111011011011110110000000100010001100101011 0001001011100110.

[`bash-parsing/lab/typed.txt`](https://github.com/quirq-ai/project-films/blob/main/bash-parsing/lab/typed.txt) · code · 10100 bytes

_Generated 2026-12-25 12:45 UTC from `main`._

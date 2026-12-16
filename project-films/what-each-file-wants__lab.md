<!-- quirq-wiki-generated repo=project-films dir=what-each-file-wants/lab -->

# project-films / what-each-file-wants/lab

Source: [what-each-file-wants/lab](https://github.com/quirq-ai/project-films/tree/main/what-each-file-wants/lab) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### film.py

Python module `film.py`.

[`what-each-file-wants/lab/film.py`](https://github.com/quirq-ai/project-films/blob/main/what-each-file-wants/lab/film.py) · code · 6260 bytes

### notes.py

Python module `notes.py`. Functions: `bits`, `codes`, `read`.

[`what-each-file-wants/lab/notes.py`](https://github.com/quirq-ai/project-films/blob/main/what-each-file-wants/lab/notes.py) · code · 3275 bytes

### others.sh

Do the voice's round numbers hold for other finished films of the batch, and not only for
one? For each: its size as dots and as a file, its whole pictures, its master, and what
happens when it is compressed a second time with the same settings (scripts/deliver.mjs).
Shebang `#!/usr/bin/env bash`. Functions: `main`, `size`, `vmaf`. Fails fast (`set -e`).

[`what-each-file-wants/lab/others.sh`](https://github.com/quirq-ai/project-films/blob/main/what-each-file-wants/lab/others.sh) · code · 2377 bytes

### out-formats.txt

Txt file `out-formats.txt`. Newer formats at other settings, 16 December 2026. The stand-
in's pictures without the sound (what-compression-keeps, 6,370 pictures), each made from its
master and scored against it: ffmpeg -i master.mp4 -an -c:v libsvtav1 -preset 5 -crf N
-pix_fmt yuv420p -svtav1-params lp=4 ffmpeg -i master.mp4 -an -c:v libx265 -preset medium
-crf N -pix_fmt yuv420p The score is VMAF's, every fifth picture (lab/run.sh has the line.

[`what-each-file-wants/lab/out-formats.txt`](https://github.com/quirq-ai/project-films/blob/main/what-each-file-wants/lab/out-formats.txt) · code · 867 bytes

### out-others.txt

Txt file `out-others.txt`. lab/others.sh on 16 December 2026: five finished films of the
batch, and a second copy of each made with the same settings. The score is VMAF's, against
the film's master.

[`what-each-file-wants/lab/out-others.txt`](https://github.com/quirq-ai/project-films/blob/main/what-each-file-wants/lab/out-others.txt) · code · 1659 bytes

### out-zip-others.txt

Txt file `out-zip-others.txt`. lab/zip-others.sh on 16 December 2026: zip on the pictures of
five finished films of the batch.

[`what-each-file-wants/lab/out-zip-others.txt`](https://github.com/quirq-ai/project-films/blob/main/what-each-file-wants/lab/out-zip-others.txt) · code · 721 bytes

### out.txt

Txt file `out.txt`. lab/run.sh on 16 December 2026. The words, the cat and the title are
final. The film file, its log and its master are those of this film's first full cut, and
the screen says so.

[`what-each-file-wants/lab/out.txt`](https://github.com/quirq-ai/project-films/blob/main/what-each-file-wants/lab/out.txt) · code · 7318 bytes

### pictures.py

Python module `pictures.py`. Functions: `jpeg`, `photo`, `letters`.

[`what-each-file-wants/lab/pictures.py`](https://github.com/quirq-ai/project-films/blob/main/what-each-file-wants/lab/pictures.py) · code · 3738 bytes

### run.sh

The lab of "What each file wants": one film's own folder. Five files (the words, a cat, the
log, the film and its title), each given the wrong compression, then the right one, then one
too many. Prints what the film shows. Nothing but programs already on this Mac; a scratch
HOME. Shebang `#!/usr/bin/env bash`. Functions: `main`, `say`, `size`, `times`, `row`,
`pin`, `once`, `vmaf`, `score`. Fails fast (`set -e`).

[`what-each-file-wants/lab/run.sh`](https://github.com/quirq-ai/project-films/blob/main/what-each-file-wants/lab/run.sh) · code · 8365 bytes

### shots.py

Python module `shots.py`. Runnable as a script via `if __name__ == '__main__'`. Functions:
`still`, `times`, `take`, `cut`.

[`what-each-file-wants/lab/shots.py`](https://github.com/quirq-ai/project-films/blob/main/what-each-file-wants/lab/shots.py) · code · 7273 bytes

### words.py

Python module `words.py`.

[`what-each-file-wants/lab/words.py`](https://github.com/quirq-ai/project-films/blob/main/what-each-file-wants/lab/words.py) · code · 667 bytes

### zip-others.sh

"A few times smaller, not hundreds": zip on the pictures of other finished films, as drawn.
24 pictures spread over each film, without any loss, then zip's method on each one's dots.
Shebang `#!/usr/bin/env bash`. Fails fast (`set -e`).

[`what-each-file-wants/lab/zip-others.sh`](https://github.com/quirq-ai/project-films/blob/main/what-each-file-wants/lab/zip-others.sh) · code · 1043 bytes

_Generated 2026-12-16 16:24 UTC from `main`._

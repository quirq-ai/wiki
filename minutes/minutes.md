<!-- quirq-wiki-generated repo=minutes dir=minutes -->

# minutes / minutes

Source: [minutes](https://github.com/quirq-ai/minutes/tree/main/minutes) in [minutes](https://github.com/quirq-ai/minutes).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### __init__.py

Minutes: a recorder that keeps everything on this computer.

[`minutes/__init__.py`](https://github.com/quirq-ai/minutes/blob/main/minutes/__init__.py) · code · 66 bytes

### __main__.py

Python module `__main__.py`. Runnable as a script via `if __name__ == '__main__'`.
Functions: `already_running`, `open_browser`, `main`.

[`minutes/__main__.py`](https://github.com/quirq-ai/minutes/blob/main/minutes/__main__.py) · code · 2588 bytes

### access.py

Who may talk to Minutes. Classes: `LocalOnly`, `SignIn`. Functions: `headers_of`,
`from_elsewhere`, `clerk_headers`, `secured`.

[`minutes/access.py`](https://github.com/quirq-ai/minutes/blob/main/minutes/access.py) · code · 9867 bytes

### accounts.py

The people who use a server, and Clerk, which signs them in. Classes: `Refused`,
`Unreachable`, `Accounts`. Functions: `host_of`.

[`minutes/accounts.py`](https://github.com/quirq-ai/minutes/blob/main/minutes/accounts.py) · code · 9687 bytes

### awake.py

Keep the computer from going to sleep while something is recording. Functions: `keep_awake`.

[`minutes/awake.py`](https://github.com/quirq-ai/minutes/blob/main/minutes/awake.py) · code · 741 bytes

### jobs.py

Background work: saving, converting and compressing recordings, each job in its own low-
priority process. Classes: `Jobs`.

[`minutes/jobs.py`](https://github.com/quirq-ai/minutes/blob/main/minutes/jobs.py) · code · 9321 bytes

### listen.py

Turn the speech in a recording into text. Runnable as a script via `if __name__ ==
'__main__'`. Functions: `sound`, `quiet_place`, `graphics_card`, `load`, `language_of`,
`hear`, `words_in`, `trimmed`, and 7 more.

[`minutes/listen.py`](https://github.com/quirq-ai/minutes/blob/main/minutes/listen.py) · code · 11201 bytes

### media.py

Turn raw captures into finished files. Runs as its own process Runnable as a script via `if
__name__ == '__main__'`. Classes: `Progress`, `Squeeze`, `Audio`. Functions: `say`,
`my_turn`, `open_media`, `first`, `codec`, `real_video`, `packets`, `decode`, and 11 more.

[`minutes/media.py`](https://github.com/quirq-ai/minutes/blob/main/minutes/media.py) · code · 20194 bytes

### server.py

The web server: the page, the recordings and what can be done with them. Classes:
`TakeOver`. Functions: `who`, `find`, `person_limit`, `room`, `need_room`, `over_limit`,
`read_body`, `view`, and 26 more.

[`minutes/server.py`](https://github.com/quirq-ai/minutes/blob/main/minutes/server.py) · code · 17269 bytes

### store.py

Recordings on disk: one folder each, with meta.json beside the media. Classes:
`OffsetMismatch`, `Closed`, `Store`.

[`minutes/store.py`](https://github.com/quirq-ai/minutes/blob/main/minutes/store.py) · code · 7040 bytes

### transcripts.py

Transcripts: which speech model to use, getting it once, and working through recordings one
by one. Classes: `Problem`, `Transcripts`. Functions: `sha256`.

[`minutes/transcripts.py`](https://github.com/quirq-ai/minutes/blob/main/minutes/transcripts.py) · code · 15485 bytes

### work.py

Heavy work runs in its own low-priority process, so neither a crash nor the load can reach
the recorder. Classes: `Line`. Functions: `cores`, `start`.

[`minutes/work.py`](https://github.com/quirq-ai/minutes/blob/main/minutes/work.py) · code · 2410 bytes

_Generated 2026-12-24 12:52 UTC from `main`._

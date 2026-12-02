<!-- quirq-wiki-generated repo=xo-space dir=services/coworker -->

# xo-space / services/coworker

Source: [services/coworker](https://github.com/quirq-ai/xo-space/tree/main/services/coworker) in [xo-space](https://github.com/quirq-ai/xo-space).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### __init__.py

Add-ons only the xo-coworker UI uses; they reuse core primitives without copying and never
write project files.

[`services/coworker/__init__.py`](https://github.com/quirq-ai/xo-space/blob/main/services/coworker/__init__.py) · code · 118 bytes

### finder.py

Find paths and matching lines in a project root via hardened git or a link-free walk;
patterns go via stdin. Classes: `Root`, `Query`. Functions: `root_of`, `paths`,
`parse_query`, `search`.

[`services/coworker/finder.py`](https://github.com/quirq-ai/xo-space/blob/main/services/coworker/finder.py) · code · 15725 bytes

### github.py

A GitHub project's pull requests, and one issue or pull request as a person opens it, for
the coworker's Issues & PRs page. Classes: `GithubRefused`. Functions: `pulls`, `item`,
`conflicting_files`.

[`services/coworker/github.py`](https://github.com/quirq-ai/xo-space/blob/main/services/coworker/github.py) · code · 13198 bytes

### regex_child.py

How a search hit is shaped, and the child process that runs a person's regex (stdlib only:
run with `python -I`). Runnable as a script via `if __name__ == '__main__'`. Functions:
`shape`, `read_text_file`, `main`.

[`services/coworker/regex_child.py`](https://github.com/quirq-ai/xo-space/blob/main/services/coworker/regex_child.py) · code · 3251 bytes

### versions.py

One project file's exact bytes at one commit, for the coworker UI's Changes view: a changed
image shown before and after, a binary downloaded as a commit had it. Classes: `Version`.
Functions: `not_found`, `bytes_at_commit`.

[`services/coworker/versions.py`](https://github.com/quirq-ai/xo-space/blob/main/services/coworker/versions.py) · code · 4951 bytes

_Generated 2026-12-02 00:33 UTC from `main`._

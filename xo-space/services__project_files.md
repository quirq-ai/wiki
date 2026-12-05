<!-- quirq-wiki-generated repo=xo-space dir=services/project_files -->

# xo-space / services/project_files

Source: [services/project_files](https://github.com/quirq-ai/xo-space/tree/main/services/project_files) in [xo-space](https://github.com/quirq-ai/xo-space).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### __init__.py

A project's files as the person reads, saves, versions and undoes them; names no agent,
imports no agent engine.

[`services/project_files/__init__.py`](https://github.com/quirq-ai/xo-space/blob/main/services/project_files/__init__.py) · code · 119 bytes

### address.py

Where a project file is, and what Space lets the person do with it. Classes: `Place`,
`FileRefused`, `Target`. Functions: `project_not_found`, `file_not_found`, `invalid_path`,
`place_changed`, `version_of`, `clean_relative`, `project_root`, `worktree_of`, and 12 more.
Contains tests.

[`services/project_files/address.py`](https://github.com/quirq-ai/xo-space/blob/main/services/project_files/address.py) · code · 15314 bytes

### changes.py

What a thread's worktree changed, or the project's own checkout (`GET /changes`), with git's
own patch for each file. Classes: `Change`, `_Repo`. Functions: `not_found`, `changes`.

[`services/project_files/changes.py`](https://github.com/quirq-ai/xo-space/blob/main/services/project_files/changes.py) · code · 33496 bytes

### checkout.py

New files whose bytes equal git's HEAD/index blob get no recorded version; when in doubt,
record. Functions: `held_by_git`.

[`services/project_files/checkout.py`](https://github.com/quirq-ai/xo-space/blob/main/services/project_files/checkout.py) · code · 4827 bytes

### edits.py

The version store: every project file change by any writer, kept in the private state root,
never in the project. Classes: `Edit`, `Content`, `_Log`, `Change`, `Seen`. Functions:
`writer`, `now_precise`, `new_id`, `state_dir`, `content_of`, `content_from_fd`,
`content_at`, `file_stamp`, and 23 more.

[`services/project_files/edits.py`](https://github.com/quirq-ai/xo-space/blob/main/services/project_files/edits.py) · code · 37407 bytes

### events.py

Publishes file.version/attributed/rescan events to async subscribers, rate-limited per path;
names no engine. Functions: `start`, `stop`, `subscribe`, `unsubscribe`, `publish`.

[`services/project_files/events.py`](https://github.com/quirq-ai/xo-space/blob/main/services/project_files/events.py) · code · 4526 bytes

### history.py

Git history of one file inside a project, for the previewer. Functions: `owning_repository`,
`file_git_history`, `safe_repo_path`, `read_file_at_commit`.

[`services/project_files/history.py`](https://github.com/quirq-ai/xo-space/blob/main/services/project_files/history.py) · code · 10866 bytes

### ops.py

The person's mkdir, rename/move, delete-to-trash and undo; entries are never followed, moves
never replace. Classes: `Moved`, `Deleted`. Functions: `not_found`, `exists`,
`worktree_gone`, `mkdir`, `rename`, `delete`, `undo`.

[`services/project_files/ops.py`](https://github.com/quirq-ai/xo-space/blob/main/services/project_files/ops.py) · code · 21954 bytes

### read.py

One project file's text, for preview and for the editor (`GET /file`). Classes: `FileText`.
Functions: `suffix`, `kind_of`, `looks_like_text`, `is_utf8_text`, `line_endings`,
`previewable`, `unsupported`, `read_text`.

[`services/project_files/read.py`](https://github.com/quirq-ai/xo-space/blob/main/services/project_files/read.py) · code · 6297 bytes

### save.py

The guarded save (`PUT /file) and undo (POST /edits/{id}/undo`). Classes: `Saved`.
Functions: `check_place`, `encode`, `file_locks`, `save`, `undo`.

[`services/project_files/save.py`](https://github.com/quirq-ai/xo-space/blob/main/services/project_files/save.py) · code · 15345 bytes

### versions.py

A file's versions for `GET /versions and GET /file?version=: the store's records plus git's
HEAD`. Classes: `Head`. Functions: `version_not_found`, `head_of`, `listing`,
`read_version`.

[`services/project_files/versions.py`](https://github.com/quirq-ai/xo-space/blob/main/services/project_files/versions.py) · code · 9534 bytes

### watch.py

Per-project watcher that records every file change as it lands, skipping noise, links and
git checkouts. Classes: `_Root`, `Watch`. Functions: `touch`.

[`services/project_files/watch.py`](https://github.com/quirq-ai/xo-space/blob/main/services/project_files/watch.py) · code · 12030 bytes

### writer_key.py

The UI writer key: proof that a save came through the coworker UI's proxy. Functions:
`key_path`, `ensure`, `current`, `matches`.

[`services/project_files/writer_key.py`](https://github.com/quirq-ai/xo-space/blob/main/services/project_files/writer_key.py) · code · 4039 bytes

_Generated 2026-12-05 14:47 UTC from `main`._

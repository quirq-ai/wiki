<!-- quirq-wiki-generated repo=xo-space dir=services/cowork_agent/storm -->

# xo-space / services/cowork_agent/storm

Source: [services/cowork_agent/storm](https://github.com/quirq-ai/xo-space/tree/main/services/cowork_agent/storm) in [xo-space](https://github.com/quirq-ai/xo-space).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### __init__.py

Storm: sessions, threads, operations and routing management.

[`services/cowork_agent/storm/__init__.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/storm/__init__.py) · code · 389 bytes

### authority.py

XO's own message tags in an agent's output (the plan's W8). Classes: `EnvelopeScanner`.

[`services/cowork_agent/storm/authority.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/storm/authority.py) · code · 1993 bytes

### composio.py

Composio in a storm session, mounted exactly as today's chat mounts it (owner §0.108; design
ch 10 §4.1). Functions: `marker`, `mounted`, `redact_token`, `filled`.

[`services/cowork_agent/storm/composio.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/storm/composio.py) · code · 4216 bytes

### file_versions.py

Joins Space's file versions with storm's running turns: attributes changes to agents and
streams file events. Classes: `_Turn`, `FileVersions`. Functions: `_project_chat`,
`_attribute_all`.

[`services/cowork_agent/storm/file_versions.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/storm/file_versions.py) · code · 11041 bytes

### health.py

Whether each runtime is usable now: one view the routes, the chats and the runtime choice
read (mixed-runtime plan, step 3). Classes: `Health`. Functions: `check`, `described`,
`known`, `check_all`, `slow`, `slow_error`.

[`services/cowork_agent/storm/health.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/storm/health.py) · code · 9097 bytes

### made.py

What a chat's threads handed the owner on purpose, one `made` row each. Classes:
`MadeRefused`, `Made`. Functions: `current`, `item_id`, `shared_path`, `file_id`, `link_id`,
`is_code`, `links`, `write_items`, and 3 more. Contains tests.

[`services/cowork_agent/storm/made.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/storm/made.py) · code · 31788 bytes

### notices.py

Space advisory notices: a crossed memory level becomes a workspace message and a coordinator
wake; a runtime's change is recorded and has the project coordinators it concerns list their
tools again. Classes: `MemoryNotices`, `RuntimeChanges`. Functions: `crossing`, `users`,
`text`, `runtime_state`, `runtime_line`.

[`services/cowork_agent/storm/notices.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/storm/notices.py) · code · 9174 bytes

### person_edits.py

Telling an agent what the person changed in its folder (owner's choice B, 5 Nov 2026).
Classes: `PersonEdits`. Functions: `note_text`.

[`services/cowork_agent/storm/person_edits.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/storm/person_edits.py) · code · 4578 bytes

### personas.py

Agents a person defines (the UI says "Agents"; the code says persona). Classes: `Problem`,
`Persona`. Functions: `parse`, `rel_path`, `listing`, `resolve`.

[`services/cowork_agent/storm/personas.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/storm/personas.py) · code · 13094 bytes

### plain.py

Plain chat on storm: what `POST /api/chat/prompt, /api/chat/abort` and `GET
/api/chat/active` do (design ch 17 §2.1, §3; ch 10 §4.1; owner §0.108, §0.109; sedc 09 #5,
#6, #12). Classes: `PlainRefused`, `Session`, `Adopted`, `Route`, `Prompt`, `_Claimed`,
`_AdoptedMeanwhile`. Functions: `running`, `route`, `prompt`, `abort`, `active`, `find`,
`request_digest`.

[`services/cowork_agent/storm/plain.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/storm/plain.py) · code · 28396 bytes

### redact.py

Redaction of what XO itself stores (storm ch 16 §3; §0.76). Classes: `_Matcher`, `_Secrets`.
Functions: `redact`, `redact_data`, `watch_env`, `add_token`, `drop_token`, `redact_logs`.

[`services/cowork_agent/storm/redact.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/storm/redact.py) · code · 14425 bytes

### runtime_policy.py

Which runtime a new thread runs on (mixed-runtime plan, step 5). Classes: `PolicyRefused`,
`NoRuntime`, `Policy`, `Choice`. Functions: `project_key`, `stored`, `effective`,
`validate`, `choose`, `read`, `write`, `set_default`, and 1 more.

[`services/cowork_agent/storm/runtime_policy.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/storm/runtime_policy.py) · code · 11298 bytes

### timers.py

The timer loop: every armed timer goes off at its time or on its event, and a lease ends
with its holder's process or its time (record design v2 §4, §5 rules 5 and 9; w5-w7-design
W6). Classes: `TimerLoop`. Functions: `_release`, `_processes`.

[`services/cowork_agent/storm/timers.py`](https://github.com/quirq-ai/xo-space/blob/main/services/cowork_agent/storm/timers.py) · code · 17806 bytes

_Generated 2026-12-24 12:54 UTC from `main`._

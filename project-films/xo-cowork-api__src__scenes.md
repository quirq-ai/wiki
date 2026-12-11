<!-- quirq-wiki-generated repo=project-films dir=xo-cowork-api/src/scenes -->

# project-films / xo-cowork-api/src/scenes

Source: [xo-cowork-api/src/scenes](https://github.com/quirq-ai/project-films/tree/main/xo-cowork-api/src/scenes) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### 01-docs.mjs

01 · The docs page. The hook: the service's own interactive docs (FastAPI's /docs, a local
run of a scratch copy on 10 Dec 2026) rise at once. On "XO Space" a small engraved label for
XO Space appears at the left, and on "runs" an arrow goes from it to the docs; on "service"
the page's own title is underlined. On "list" a bracket marks the routes and the caption
block counts the paths in the docs up to 155 (175 operations), landing on "routes".

[`xo-cowork-api/src/scenes/01-docs.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-cowork-api/src/scenes/01-docs.mjs) · code · 3290 bytes

### 02-name.mjs

02 · The name and the promise. The kicker, then the name set word by word on "XO", "Cowork"
and "API" (the title of its own docs page). Three cards name what the film will show, each
rising on its word: the routers it owns ("owns"), the skill it spells for each agent
("briefs") and the browser sign-in that tells it who you are ("knows"). Provides a default
export as the module's public entry.

[`xo-cowork-api/src/scenes/02-name.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-cowork-api/src/scenes/02-name.mjs) · code · 3462 bytes

### 04-routers.mjs

04 · The routers. The server box draws under "By default" and is named on "listens"; the
port, 5002 by default, lands on "five"; on "router" the bus draws and the ten routers come
up one by one through "every job", each with its prefix and what it owns. The last row, in
the accent, is the active agent's own routes (Claude Code's remote control), mounted only
while that agent is active.

[`xo-cowork-api/src/scenes/04-routers.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-cowork-api/src/scenes/04-routers.mjs) · code · 2865 bytes

### 05-route-list.mjs

05 · The route list. The docs page's own list of routes (a local run, 10 Dec 2026), in the
order the code mounts its routers (routers/cowork_agent/__init__.py:50-75).

[`xo-cowork-api/src/scenes/05-route-list.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-cowork-api/src/scenes/05-route-list.mjs) · code · 5024 bytes

### 06-fresh-copy.mjs

06 · A fresh copy. Five read-only requests to a scratch copy started with an empty home
folder (127.0.0.1:47391, 10 Dec 2026), typeset from the saved output; "…" marks the health
line's middle fields, left out.

[`xo-cowork-api/src/scenes/06-fresh-copy.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-cowork-api/src/scenes/06-fresh-copy.mjs) · code · 4104 bytes

### 07-skills.mjs

07 · Skills. A request from the front end draws on "Ask" (the prompt text is made up); its
agent_type is underlined on "code writer". On "spells" the one rule draws (lower case, "_"
becomes "-") and gives code-writer; on "way" it forks, Claude Code's spelling arrives on
"each" (looked up in its manifest's skills map: /code-writer) and Codex's on "agent" (a
dollar sign, then the name: $code-writer).

[`xo-cowork-api/src/scenes/07-skills.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-cowork-api/src/scenes/07-skills.mjs) · code · 3970 bytes

### 08-argv.mjs

08 · Two command lines. The argument lists each adapter's own _build_cmd returns for a new
session, printed by a probe on 10 Dec 2026 (no agent was started); "…" stands for the
scratch folder's path, left out.

[`xo-cowork-api/src/scenes/08-argv.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-cowork-api/src/scenes/08-argv.mjs) · code · 4331 bytes

### 10-ids.mjs

10 · Two IDs. The project's session index, sessionslist.json, draws on "conversation"; on
"two" its two ID rows light (the values are the probe's scratch run). On "XO's" the front
end draws with the session_id that POST /api/chat/prompt answers (a fresh uuid4) and its
link to sessionId; on "agent" the agents' own stores draw with the link from
nativeSessionId; on "keeps" the notes say where the conversation itself lives.

[`xo-cowork-api/src/scenes/10-ids.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-cowork-api/src/scenes/10-ids.mjs) · code · 3536 bytes

### 11-index.mjs

11 · The index. The real sessionslist.json a probe made on 10 Dec 2026 with the adapters'
own write_preliminary_entry, the way a new session starts (no agent ran); "…" marks the
fields left out (the scratch folder's path, the backend, the time and the usage counts).

[`xo-cowork-api/src/scenes/11-index.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-cowork-api/src/scenes/11-index.mjs) · code · 3869 bytes

### 12-signin.mjs

12 · Sign-in. The three lifelines draw first: the front end, this service and the XO
platform it asks (api-swarm-beta.xo.builders by default).

[`xo-cowork-api/src/scenes/12-signin.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-cowork-api/src/scenes/12-signin.mjs) · code · 3613 bytes

### 13-safe-view.mjs

13 · The safe view. The docs page's own try-out of GET /xo-auth/state on the scratch run (10
Dec 2026, before any sign-in).

[`xo-cowork-api/src/scenes/13-safe-view.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-cowork-api/src/scenes/13-safe-view.mjs) · code · 4244 bytes

### 14-close.mjs

14 · Close. On "XO" the XO mark draws (the product's chevrons, brand/xo-logo.svg) and the
name draws its outline and fills through "Cowork API"; a small engraving of the docs page,
the callback to the open, draws after the name; the tagline lands on its words (local,
control plane, for AI, coding agents). On "behind" the XO Space label of the open comes back
and on "XO Space" its arrow reaches the service again.

[`xo-cowork-api/src/scenes/14-close.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-cowork-api/src/scenes/14-close.mjs) · code · 7900 bytes

### _cw.mjs

Shared build-time pieces for the XO Cowork API scenes: CSS and markup only (a scene's motion
is serialised on its own and can import nothing). The plate CSS, the mount and the XO mark
follow the XO Space film's _xo.mjs, so the two films of the pair look alike. Notable
exports: `mount`, `term`, `PLATE_CSS`, `TERM_CSS`, `CALLOUT_CSS`, `MARK`, `MARK_CSS`.

[`xo-cowork-api/src/scenes/_cw.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-cowork-api/src/scenes/_cw.mjs) · code · 5930 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

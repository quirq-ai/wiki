<!-- quirq-wiki-generated repo=project-films dir=hub/assets/plates/src -->

# project-films / hub/assets/plates/src

Source: [hub/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/hub/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### agent.mjs

agent: MAKING AN AGENT. What `hub agent create euler` does (cli/src/cli.ts:932-968 and
module/src/index.ts:1018-1040): the owner's CLI mints a fresh identity (cli.ts:937-941), the
hub writes the agent row (public), keeps its token in agent_secret (private,
index.ts:203-204; read back only by owners, index.ts:1069-1075) and adds it to the team as a
member (index.ts:1035), never an owner (index.ts:658).

[`hub/assets/plates/src/agent.mjs`](https://github.com/quirq-ai/project-films/blob/main/hub/assets/plates/src/agent.mjs) · code · 7498 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`hub/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/hub/assets/plates/src/example.mjs) · code · 2455 bytes

### folder.mjs

folder: THE WHOLE HUB, ONE FOLDER. `hub clone acme` then `hub sync --watch --auto`
(README:74-77; cli/src/hubsync.ts:1-9): a clone of every project side by side, kept current
by one process with one connection. It follows two tables: a new row in project is cloned
(hubsync.ts:94, 140-149), a moved row in git_ref wakes that project's autosync
(hubsync.ts:104-105, 199), which also steps every 3 s (cli.ts:864).

[`hub/assets/plates/src/folder.mjs`](https://github.com/quirq-ai/project-films/blob/main/hub/assets/plates/src/folder.mjs) · code · 5441 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`hub/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/hub/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`hub/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/hub/assets/plates/src/lib.mjs) · code · 9082 bytes

### measured.mjs

measured: NINE PUSHES, MEASURED. A LOCAL RUN of quirq-ai/hub at 37485d1 on one laptop, 10
Dec 2026 (FACTS.md, Local run): bo pushed one commit to site with plain git, nine times, and
a script polled the three other copies (ada's `hub project sync --watch --auto`, bo's whole-
hub folder under `hub sync --watch --auto`, euler's `hub agent run`) until each held the
commit.

[`hub/assets/plates/src/measured.mjs`](https://github.com/quirq-ai/project-films/blob/main/hub/assets/plates/src/measured.mjs) · code · 3424 bytes

### remote.mjs

remote: A REMOTE NAMED HUB. Plain git talks to the hub through git-remote-hub, a remote
helper git starts for any hub:// URL (cli/src/remote.ts:1-10; cli/package.json:11-14), on a
remote named hub (cli/src/url.ts:11), so origin stays free for GitHub (README:37-44).

[`hub/assets/plates/src/remote.mjs`](https://github.com/quirq-ai/project-films/blob/main/hub/assets/plates/src/remote.mjs) · code · 5759 bytes

_Generated 2026-12-10 21:30 UTC from `main`._

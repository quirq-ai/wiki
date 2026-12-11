<!-- quirq-wiki-generated repo=project-films dir=executor/src/scenes -->

# project-films / executor/src/scenes

Source: [executor/src/scenes](https://github.com/quirq-ai/project-films/tree/main/executor/src/scenes) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### 01-somewhere.mjs

01 · Somewhere to run. The hook: the plate `turns` engraves from the first frame. The
agent's turns ask for shell commands (EXAMPLE commands, labelled on the plate); on
"somewhere" the accent carries them into an unnamed dashed box, and its title arrives. The
box's answers (keyed groups) stay hidden until the close. Provides a default export as the
module's public entry.

[`executor/src/scenes/01-somewhere.mjs`](https://github.com/quirq-ai/project-films/blob/main/executor/src/scenes/01-somewhere.mjs) · code · 1372 bytes

### 02-this-is-executor.mjs

02 · This is Executor. 01's plate sinks to a ghost (the cross seam); the name draws its
outline on "Executor" and fills; the README's own line (README.md:3) sits under it; on "each
chat", three chats, each over its own executor (README.md:3 "One executor runs for one
chat"), draw on. The chats and boxes are illustrative glyphs. Provides a default export as
the module's public entry.

[`executor/src/scenes/02-this-is-executor.mjs`](https://github.com/quirq-ai/project-films/blob/main/executor/src/scenes/02-this-is-executor.mjs) · code · 4258 bytes

### 04-one-per-chat.mjs

04 · One per chat. The README's "How it fits" (README.md:12-23) as the plate `fit`: the
Agents Hub, the OpenAI Agents API session and Launchpad engrave first; then the README's
steps draw on as the narrator names them: a chat on "chat", 1 the session on "opens", 2 the
app on "Launchpad", 3 the image (supervisor, codex exec-server, the health probe) on
"executor", the accent DIALS OUT on "dials", and 4 the deletion on "ends".

[`executor/src/scenes/04-one-per-chat.mjs`](https://github.com/quirq-ai/project-films/blob/main/executor/src/scenes/04-one-per-chat.mjs) · code · 2209 bytes

### 05-what-is-installed.mjs

05 · What is installed. Left, the repo's own Dockerfile (lines 5, 6, 12 to 16 and 29 to 32;
long lines wrapped, "…" for lines left out). Right, a LOCAL RUN: the image built from it,
asked for its tools' versions with no network (FACTS.md "Local runs", run T; codex itself
was not run; the long list of commands inside the quoted argument is shown as "…").

[`executor/src/scenes/05-what-is-installed.mjs`](https://github.com/quirq-ai/project-films/blob/main/executor/src/scenes/05-what-is-installed.mjs) · code · 4205 bytes

### 07-not-root.mjs

07 · Not root (night). LOCAL RUN A's log, its first eleven lines (the executor's own UTC
time kept, the docker timestamp column left out), then LOCAL RUN B's process list read from
/proc (the reader's own line left out). codex exec-server was replaced by a stand-in that
prints what it was given and runs three made-up commands (FACTS.md "Local runs").

[`executor/src/scenes/07-not-root.mjs`](https://github.com/quirq-ai/project-films/blob/main/executor/src/scenes/07-not-root.mjs) · code · 4946 bytes

### 08-checked-first.mjs

08 · Checked first (night). A LOCAL RUN: a bash session on this Mac (FACTS.md "Local runs",
the refusals, 22:48 UTC), the second to the fifth runs of executor.mjs with made-up bad
settings (the first gives the same message as the second): a malformed id, an http address,
no key, a folder outside /workspace/. Each is refused before anything starts and `echo $?`
prints 1.

[`executor/src/scenes/08-checked-first.mjs`](https://github.com/quirq-ai/project-films/blob/main/executor/src/scenes/08-checked-first.mjs) · code · 4276 bytes

### 09-started-again.mjs

09 · Started again (night). The plate `backoff`: the rule from executor.mjs:62 and the waits
the supervisor really made in LOCAL RUN A (FACTS.md "Local runs"). Each exit (x) and each
wait draws on the number the narrator says, and the HUD's RESTARTS (run A's /healthz count)
ticks with the exits: 1 on "dies", then 2, 3 and 4 with the six, twelve and twenty-four
second waits, 5 to 7 on "thirty", where the 30 s cap draws in the accent.

[`executor/src/scenes/09-started-again.mjs`](https://github.com/quirq-ai/project-films/blob/main/executor/src/scenes/09-started-again.mjs) · code · 2608 bytes

### 10-close.mjs

10 · Close. Dawn returns (the engine blends night back to paper) over the open's plate,
which now gets its answers on the narrator's words (README.md:3-5, 57-58): ONE CHAT under
the turns, the box drawn solid and named EXECUTOR with ONE CONTAINER, and UNPRIVILEGED · UID
1000 at the user.

[`executor/src/scenes/10-close.mjs`](https://github.com/quirq-ai/project-films/blob/main/executor/src/scenes/10-close.mjs) · code · 6304 bytes

### _mount.mjs

Plate placement shared by the plate scenes: 1600x1000 at 0.9, its y 40 at screen y 150
(Book's placement, book/src/scenes/_mount.mjs). Notable exports: `PL`, `PX`, `PY`.

[`executor/src/scenes/_mount.mjs`](https://github.com/quirq-ai/project-films/blob/main/executor/src/scenes/_mount.mjs) · code · 312 bytes

### _term.mjs

Typeset terminal and code cards (the pattern of xo-claude-plugin/src/scenes/_term.mjs).
Their text is copied character for character from a run on this Mac (FACTS.md "Local runs")
or from the repo's own files; "…" marks what is left out (whole lines, or a long run of
commands inside a quoted argument). STORYBOARD.md says what each card leaves out. Notable
exports: `termCard`, `termCss`, `bar`.

[`executor/src/scenes/_term.mjs`](https://github.com/quirq-ai/project-films/blob/main/executor/src/scenes/_term.mjs) · code · 2959 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

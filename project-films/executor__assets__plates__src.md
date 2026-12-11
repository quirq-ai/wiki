<!-- quirq-wiki-generated repo=project-films dir=executor/assets/plates/src -->

# project-films / executor/assets/plates/src

Source: [executor/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/executor/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### backoff.mjs

backoff: STARTED AGAIN. The supervisor's restart rule (executor.mjs:56-65) as a bar chart of
the waits it really made in LOCAL RUN A (FACTS.md "Local runs"): the stand-in for exec-
server exited at once every time, and the supervisor waited 3, 6, 12, 24, 30 and 30 s before
starting it again (the times under the bars are the restarts in the executor's own log). The
seventh wait was cut short when the run was stopped at 22:46:21.

[`executor/assets/plates/src/backoff.mjs`](https://github.com/quirq-ai/project-films/blob/main/executor/assets/plates/src/backoff.mjs) · code · 4101 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`executor/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/executor/assets/plates/src/example.mjs) · code · 2455 bytes

### fit.mjs

fit: ONE PER CHAT. The README's "How it fits" (README.md:12-23) as a plate: the Agents Hub,
the OpenAI Agents API session ("the agent's turns") and Launchpad ("a platform that runs
apps on Kubernetes") engrave first.

[`executor/assets/plates/src/fit.mjs`](https://github.com/quirq-ai/project-films/blob/main/executor/assets/plates/src/fit.mjs) · code · 6784 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). (The pattern of the Book film's
plates, book/assets/plates/src/keyed.mjs.) Notable exports: `appendKeyed`, `dashed`.

[`executor/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/executor/assets/plates/src/keyed.mjs) · code · 1588 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`executor/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/executor/assets/plates/src/lib.mjs) · code · 9082 bytes

### turns.mjs

turns: SOMEWHERE TO RUN. The open's plate. On the left, the agent's turns (the README's own
words for the session, README.md:14), each asking for a shell command: the commands are
EXAMPLE commands, labelled so. On the right, an unnamed dashed box: somewhere to run them,
with what that place needs, from README.md:3-5: a shell for the commands, a workspace
folder, and a user to run them as.

[`executor/assets/plates/src/turns.mjs`](https://github.com/quirq-ai/project-films/blob/main/executor/assets/plates/src/turns.mjs) · code · 5116 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

<!-- quirq-wiki-generated repo=project-films dir=xo-plugins/assets/plates/src -->

# project-films / xo-plugins/assets/plates/src

Source: [xo-plugins/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/xo-plugins/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### anatomy.mjs

anatomy: inside a plugin (FACTS.md "F05"). The folder plugins/xo/ as the repo holds it: the
manifest .claude-plugin/plugin.json (name xo, version 0.1.0), .mcp.json (one server, xo,
type http, https://app.xo.builders/mcp), skills/launchpad/SKILL.md and skills/agents-hub/
(SKILL.md and connect-hub.mjs).

[`xo-plugins/assets/plates/src/anatomy.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-plugins/assets/plates/src/anatomy.mjs) · code · 6138 bytes

### device.mjs

device: connect once, with the hub's device login (FACTS.md "F10"), from the agents-hub
skill and its script (AH:11-27; connect-hub.mjs).

[`xo-plugins/assets/plates/src/device.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-plugins/assets/plates/src/device.mjs) · code · 7774 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`xo-plugins/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-plugins/assets/plates/src/example.mjs) · code · 2455 bytes

### handoff.mjs

handoff: hand a task off (FACTS.md "F09"), from the agents-hub skill (AH:8-9, 30-86).

[`xo-plugins/assets/plates/src/handoff.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-plugins/assets/plates/src/handoff.mjs) · code · 7663 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`xo-plugins/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-plugins/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`xo-plugins/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-plugins/assets/plates/src/lib.mjs) · code · 9082 bytes

### reach.mjs

reach: the hook. From Claude Code with the xo plugin, two reaches (FACTS.md "F05"): through
XO's MCP server to your Launchpad apps (README.md:39-40; LP:3 "reading, creating, changing
or fixing them"), and through the agents-hub skill to your own Agents Hub, where a coding
task runs as a chat with its own sandbox and Claude checks back later (README.md:43, AH:3,
8-9).

[`xo-plugins/assets/plates/src/reach.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-plugins/assets/plates/src/reach.mjs) · code · 6023 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

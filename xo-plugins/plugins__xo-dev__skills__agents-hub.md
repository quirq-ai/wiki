<!-- quirq-wiki-generated repo=xo-plugins dir=plugins/xo-dev/skills/agents-hub -->

# xo-plugins / plugins/xo-dev/skills/agents-hub

Source: [plugins/xo-dev/skills/agents-hub](https://github.com/quirq-ai/xo-plugins/tree/main/plugins/xo-dev/skills/agents-hub) in [xo-plugins](https://github.com/quirq-ai/xo-plugins).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### SKILL.md

Markdown page “Agents Hub”. Agents Hub hand-off. Run coding tasks in the background on the
user's own Agents Hub (a cloud sandbox that can work on GitHub as the user), and check on
them later. Use when the user asks to run work in the background or on their hub, or asks
about their hub tasks.

[`plugins/xo-dev/skills/agents-hub/SKILL.md`](https://github.com/quirq-ai/xo-plugins/blob/main/plugins/xo-dev/skills/agents-hub/SKILL.md) · code · 4100 bytes

### hub.mjs

Talk to the user's Agents Hub: connect with the hub's device login, then start and follow
tasks. Every call goes through this script, so it runs the same in any shell (PowerShell,
bash, zsh) and the hub token never passes through the shell or the conversation.

[`plugins/xo-dev/skills/agents-hub/hub.mjs`](https://github.com/quirq-ai/xo-plugins/blob/main/plugins/xo-dev/skills/agents-hub/hub.mjs) · code · 12468 bytes

_Generated 2026-12-24 12:54 UTC from `main`._

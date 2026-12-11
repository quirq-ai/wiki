<!-- quirq-wiki-generated repo=project-films dir=claude-code/assets/plates/src -->

# project-films / claude-code/assets/plates/src

Source: [claude-code/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/claude-code/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### box.mjs

box: THE BOX. The film's opening image, and its ghost at the close. One container in side
elevation (a cutaway shows the command it starts, README.md:23), its /data volume beside it
(Dockerfile:21,25), and the Remote Control path out to claude.ai/code in a browser and the
Claude app on a phone (README.md:3-5; the docs name iOS and Android, FACTS.md). The browser
and phone are plain line drawings, nobody's interface, and carry no logo.

[`claude-code/assets/plates/src/box.mjs`](https://github.com/quirq-ai/project-films/blob/main/claude-code/assets/plates/src/box.mjs) · code · 5892 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`claude-code/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/claude-code/assets/plates/src/example.mjs) · code · 2455 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`claude-code/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/claude-code/assets/plates/src/keyed.mjs) · code · 1020 bytes

### keys.mjs

keys: WHY NOT A TOKEN (scene 09). Two ways up to one gate, Remote Control. Above, a long-
lived token from `claude setup-token` (CLAUDE_CODE_OAUTH_TOKEN), inference-only, which
Remote Control refuses (README.md:30-33; the docs: such a token "can't establish Remote
Control sessions").

[`claude-code/assets/plates/src/keys.mjs`](https://github.com/quirq-ai/project-films/blob/main/claude-code/assets/plates/src/keys.mjs) · code · 5162 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`claude-code/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/claude-code/assets/plates/src/lib.mjs) · code · 9082 bytes

### link.mjs

link: THE CONNECT LINK (scene 10). The link the LOCAL RUN printed, its token cut to three
characters, in an address bar: everything before the # is what the browser asks the
container for; the token after it is never sent (a fragment is not sent in requests or
Referer headers, README.md:37-38; server.mjs:118). Under it, the request itself, GET
/connect, with no token in it.

[`claude-code/assets/plates/src/link.mjs`](https://github.com/quirq-ai/project-films/blob/main/claude-code/assets/plates/src/link.mjs) · code · 2840 bytes

### path.mjs

path: THE REMOTE CONTROL PATH (scene 07). The container runs `claude remote-control --name
film-demo` (the LOCAL RUN's log line, server.mjs:94-96); the path leads to claude.ai/code in
a browser and the Claude app on a phone, where the session is picked by its name ("--name
sets a custom session title visible in the session list at claude.ai/code", the Remote
Control docs; README.md:23-24).

[`claude-code/assets/plates/src/path.mjs`](https://github.com/quirq-ai/project-films/blob/main/claude-code/assets/plates/src/path.mjs) · code · 5862 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

<!-- quirq-wiki-generated repo=project-films dir=claude-code/src/scenes -->

# project-films / claude-code/src/scenes

Source: [claude-code/src/scenes](https://github.com/quirq-ai/project-films/tree/main/claude-code/src/scenes) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### 01-in-a-box.mjs

01 · In a box. The hook: the container engraves itself at once, its cutaway showing the
command it starts; the Remote Control stem draws out of it on "driven", the browser
(claude.ai/code) on "browser" and the phone (the Claude app) on "phone" (README.md:3-5).
Provides a default export as the module's public entry.

[`claude-code/src/scenes/01-in-a-box.mjs`](https://github.com/quirq-ai/project-films/blob/main/claude-code/src/scenes/01-in-a-box.mjs) · code · 1955 bytes

### 02-this-is-claude-code.mjs

02 · This is claude-code. The box from 01 sinks to a ghost (a cross dissolve); the name
draws its outline on "claude-code" and fills; the README's own first line sits under it
(README.md:3) on "container"; two pills land on their words: the command it keeps running on
"Remote" (README.md:23) and your own subscription, no API key, on "no" (README.md:3-5),
where the HUD badge glows. Provides a default export as the module's public entry.

[`claude-code/src/scenes/02-this-is-claude-code.mjs`](https://github.com/quirq-ai/project-films/blob/main/claude-code/src/scenes/02-this-is-claude-code.mjs) · code · 4685 bytes

### 04-the-image.mjs

04 · The image. The Dockerfile as a code card, its own text character for character with its
line numbers (Dockerfile:5-28; "…" marks lines left out: 11-12, 14-18 and 27; blank lines
are not shown). Beside it the count, 28 LINES (wc -l). The pinned version is underlined on
"pinned", USER node on "ordinary", the volume on "volume", and the comment that says what
lives there on "sign-in". Provides a default export as the module's public entry.

[`claude-code/src/scenes/04-the-image.mjs`](https://github.com/quirq-ai/project-films/blob/main/claude-code/src/scenes/04-the-image.mjs) · code · 5615 bytes

### 05-the-connect-link.mjs

05 · The CONNECT link. Two cards. Above, the README's three commands (README.md:10-12),
typed on as the narrator says build and run; they were not run for the film (no image was
built). Below, the first lines server.mjs printed in the LOCAL RUN on this Mac (FACTS.md,
run A, verbatim; the token cut to its first three characters): the CONNECT link is
underlined on "CONNECT". Provides a default export as the module's public entry.

[`claude-code/src/scenes/05-the-connect-link.mjs`](https://github.com/quirq-ai/project-films/blob/main/claude-code/src/scenes/05-the-connect-link.mjs) · code · 2916 bytes

### 06-sign-in.mjs

06 · Sign in. The connect page in its sign-in state, from the LOCAL RUN (FACTS.md:
server.mjs at 2b7fda8 on this Mac with a stand-in `claude`; nothing signed in). Step 1 is
ringed on "sign", the code field on "paste", the Connect button on "back"; the HUD's SIGN-
INS ticks 0 to 1 as the code goes back (server.mjs:87; the LOCAL RUN's page then read
"Remote Control is on", scene 07).

[`claude-code/src/scenes/06-sign-in.mjs`](https://github.com/quirq-ai/project-films/blob/main/claude-code/src/scenes/06-sign-in.mjs) · code · 3364 bytes

### 07-remote-control.mjs

07 · Remote Control. Top left, the connect page after the code went back, from the LOCAL RUN
(FACTS.md): "Remote Control is on. Open claude.ai/code or the Claude app and pick film-
demo." Below and right, the path plate: the container running `claude remote-control --name
film-demo` (the LOCAL RUN's log line).

[`claude-code/src/scenes/07-remote-control.mjs`](https://github.com/quirq-ai/project-films/blob/main/claude-code/src/scenes/07-remote-control.mjs) · code · 3840 bytes

### 09-why-not-a-token.mjs

09 · Why not a token (night). The gate plate: Remote Control, the container and the gate
engrave first.

[`claude-code/src/scenes/09-why-not-a-token.mjs`](https://github.com/quirq-ai/project-films/blob/main/claude-code/src/scenes/09-why-not-a-token.mjs) · code · 2700 bytes

### 10-the-link.mjs

10 · The link (night). The CONNECT link from the LOCAL RUN's logs in an address bar, its
token cut to three characters. The token lights on "token", its bracket and "never sent" on
"hash", the address's bracket on "browsers", and the request itself, GET /connect, with no
token in it, on "never" (README.md:37-38; server.mjs:118,134).

[`claude-code/src/scenes/10-the-link.mjs`](https://github.com/quirq-ai/project-films/blob/main/claude-code/src/scenes/10-the-link.mjs) · code · 3445 bytes

### 11-the-script.mjs

11 · The script (night). The entry script as a code card, its own lines with their numbers
(server.mjs:24, 38, 111-113, 189; "…" marks lines left out), and under it the LOCAL RUN's
logs (FACTS.md, runs A and B, verbatim; the scratch path shortened to …/work, the token cut,
and "shutting down" between the runs left out as "…").

[`claude-code/src/scenes/11-the-script.mjs`](https://github.com/quirq-ai/project-films/blob/main/claude-code/src/scenes/11-the-script.mjs) · code · 7119 bytes

### 12-close.mjs

12 · Close.

[`claude-code/src/scenes/12-close.mjs`](https://github.com/quirq-ai/project-films/blob/main/claude-code/src/scenes/12-close.mjs) · code · 6830 bytes

### _mount.mjs

A crop of a real capture in a mount. CROP is in the capture's 1x pixels (1600 wide; the 2x
file is used for sharpness), M is the mount on screen (x, y, w; the height follows the
crop). X and Y map capture pixels to screen pixels for callouts. The camera, if any, moves
the inner .cam wrapper, never the mount's clip. Notable exports: `mount`, `PL`, `PX`, `PY`.

[`claude-code/src/scenes/_mount.mjs`](https://github.com/quirq-ai/project-films/blob/main/claude-code/src/scenes/_mount.mjs) · code · 1419 bytes

### _term.mjs

Typeset terminal and code cards (from the xo-claude-plugin film). Their text is copied
character for character from the repo's own files (Dockerfile, README.md, server.mjs) or
from the LOCAL RUN's logs (FACTS.md); "…" marks what is left out: whole lines, the rest of a
token, or a scratch path (STORYBOARD.md says which). Notable exports: `termCard`, `termCss`,
`bar`.

[`claude-code/src/scenes/_term.mjs`](https://github.com/quirq-ai/project-films/blob/main/claude-code/src/scenes/_term.mjs) · code · 2828 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

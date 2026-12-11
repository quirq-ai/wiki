<!-- quirq-wiki-generated repo=project-films dir=xo/src/scenes -->

# project-films / xo/src/scenes

Source: [xo/src/scenes](https://github.com/quirq-ai/project-films/tree/main/xo/src/scenes) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### 01-nothing-saved.mjs

01 · Nothing saved. The hook: `xo status` from the LOCAL RUN (an empty HOME, so nothing is
saved), typed on at once, then its three real rows. "not logged in; run xo login" is
underlined on "saved"; each row lights, with a leader and a label, on its own word: the xo
server on "server", XO's cloud API on "XO's", GitHub on "GitHub". Provides a default export
as the module's public entry.

[`xo/src/scenes/01-nothing-saved.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo/src/scenes/01-nothing-saved.mjs) · code · 1625 bytes

### 02-this-is-xo.mjs

02 · This is xo. The status card from 01 arrives as 01 left it, then sinks to a ghost; the
name draws its outline on "xo" and fills; the promise rises on "command"; the two chapters
arrive as tabs on "sign" (I) and "build" (II). Provides a default export as the module's
public entry.

[`xo/src/scenes/02-this-is-xo.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo/src/scenes/02-this-is-xo.mjs) · code · 4111 bytes

### 04-the-browser.mjs

04 · The browser. The login plate (weblogin.py, server.py:1305-1376): the four lifelines
engrave first, then steps 1 to 4 draw on as the narrator names them: the question to the
server on "asks", the sign-in opened on "opens", you at Clerk on "browser", the code back to
127.0.0.1 on "waits". Steps 5 to 8 belong to 05 and stay hidden here. The HUD turns to WAIT
· SECONDS 300 (weblogin.py:27) on "waits".

[`xo/src/scenes/04-the-browser.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo/src/scenes/04-the-browser.mjs) · code · 1907 bytes

### 05-the-key.mjs

05 · The key. A pan across the same sheet as 04: steps 1 to 4 stand as 04 left them and the
camera eases toward the lower half, where steps 5 to 8 draw on: the code and verifier to the
server on "server", the swap with Clerk on "swap" (who you are on "account"), the key, in
the accent, on "key", and the rule (reused if 7 or more days are left, else new for 90) on
"reused". The HUD turns to KEY · DAYS 90 on "ninety" (server.py:246).

[`xo/src/scenes/05-the-key.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo/src/scenes/05-the-key.mjs) · code · 2267 bytes

### 06-one-file.mjs

06 · One file. The keyfile plate (cli.py:652-731, client.py:142-204): the three heads
engrave first; the check goes out on "checks" and comes back on "XO" (404 for a space id no
space has means the key works); the folder, the file and its JSON on "saves"; the lock and
the mode, in the accent, on "only"; where the key may go just after "read". Provides a
default export as the module's public entry.

[`xo/src/scenes/06-one-file.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo/src/scenes/06-one-file.mjs) · code · 1933 bytes

### 07-status-page.mjs

07 · The status page. https://xo.quirq.dev itself, captured live on 10 Dec 2026 at 06:48 UTC
with the browser's clock on UTC (so the page's own "Updated 6:48:16 AM" is UTC). Nothing on
the page is covered or retouched.

[`xo/src/scenes/07-status-page.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo/src/scenes/07-status-page.mjs) · code · 3696 bytes

### 09-a-space.mjs

09 · A space. The space plate (server.py:199, 2060; workspace.py:214-233; gitops.py:3-5):
the record's frame, ./dev/ and github.com engrave first; the name on "name"; the ten slots
and the three repos on "ten" (the HUD turns to REPOS · PER SPACE 10); the refs on "branch",
"tag" and "commit", one each; the install on "install"; the clones from GitHub, in the
accent, on "clones". Provides a default export as the module's public entry.

[`xo/src/scenes/09-a-space.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo/src/scenes/09-a-space.mjs) · code · 2519 bytes

### 10-a-kind.mjs

10 · A kind. The real dry run from the LOCAL RUN, in a real terminal's order (stdout, then
the two stderr lines): `xo create space my-first-space codex --volume-size 20 --dry-run`.
Nothing is sent (cli.py:96-99). The command types on; the request arrives dim.

[`xo/src/scenes/10-a-kind.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo/src/scenes/10-a-kind.mjs) · code · 4791 bytes

### 11-an-invite.mjs

11 · An invite. The share plate (cli.py:1242-1251, server.py:2215-2338): the four heads
engrave first; the request on "share"; the lookup at Clerk on "user"; the invite into bob's
list only, in the accent, on "invite" (the HUD turns to INVITES · AT MOST 20,
server.py:205); its card fills on "name" and "repos"; what is not in it is struck on
"nothing"; the answer, never sooner than 1.5 s, closes the sequence on "else".

[`xo/src/scenes/11-an-invite.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo/src/scenes/11-an-invite.mjs) · code · 2877 bytes

### 12-accept.mjs

12 · Accept. Excerpts of the real `xo accept --help` and `xo install --help` from the LOCAL
RUN ("…" marks the lines left out: the usage and the options every command shares).

[`xo/src/scenes/12-accept.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo/src/scenes/12-accept.mjs) · code · 4558 bytes

### 13-close.mjs

13 · Close. The status card from the hook returns as a ghost, drifting back; the three
commands of the film set on their words (xo login on "Sign", xo share on "share", xo install
on "install"); the name draws its outline on "xo" and fills (the HUD returns to COMMANDS
21); the tagline on "command"; the status page and the repo after "API"; the maker's credit
settles under them (MADE BY QuirqAI, with the q mark).

[`xo/src/scenes/13-close.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo/src/scenes/13-close.mjs) · code · 6657 bytes

### _mount.mjs

A crop of a real capture in a mount. CROP is in the capture's 1x pixels (capW wide; the 2x
file is used for sharpness), M is the mount on screen (x, y, w; the height follows the
crop). X and Y map capture pixels to screen pixels for callouts. The camera, if any, moves
the inner .cam wrapper, never the mount's clip. Notable exports: `mount`, `PL`, `PX`, `PY`.

[`xo/src/scenes/_mount.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo/src/scenes/_mount.mjs) · code · 1432 bytes

### _term.mjs

Typeset terminal cards. The text is xo's real output from the LOCAL RUN (FACTS.md: the clone
at e01146c, a new empty HOME, COLUMNS=80), copied character for character; "…" marks lines
left out. The status card is the hook (01) and returns as a ghost under the name (02) and
the close (13), so all three build it here with their own id prefix. Notable exports:
`statusCard`, `termCard`, `termCss`, `ST`, `stMid`, `statusCss`.

[`xo/src/scenes/_term.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo/src/scenes/_term.mjs) · code · 4605 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

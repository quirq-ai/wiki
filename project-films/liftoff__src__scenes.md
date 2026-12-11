<!-- quirq-wiki-generated repo=project-films dir=liftoff/src/scenes -->

# project-films / liftoff/src/scenes

Source: [liftoff/src/scenes](https://github.com/quirq-ai/project-films/tree/main/liftoff/src/scenes) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### 01-three-commands.mjs

01 · Three commands. The hook: the three docker commands Launchpad shows for an app (the
README's own example, README:17-21) type onto an engraved terminal inside two seconds. On
"push password" a masked slip for that app's push account stamps under the card (the account
is the README's; the dots stand for a password and spell nothing).

[`liftoff/src/scenes/01-three-commands.mjs`](https://github.com/quirq-ai/project-films/blob/main/liftoff/src/scenes/01-three-commands.mjs) · code · 4322 bytes

### 02-liftoff.mjs

02 · Liftoff. The card from 01 sinks to a ghost; the name draws its outline on "Liftoff" and
fills; the README's own first line sits under it (README:3); then the promise arrives on its
words: the passwords kept encrypted on this computer (README:3, 160), and the sequence it
runs, login, build and push, ending in the registry check, in the accent (README:3,
166-176). Provides a default export as the module's public entry.

[`liftoff/src/scenes/02-liftoff.mjs`](https://github.com/quirq-ai/project-films/blob/main/liftoff/src/scenes/02-liftoff.mjs) · code · 5740 bytes

### 04-paste.mjs

04 · Paste. The real Add an app dialog (local run, 10 Dec 2026, scratch HOME, served on
127.0.0.1) with the README's three example commands pasted in; the dialog was never saved
and nothing was sent anywhere (the parsing runs in the page).

[`liftoff/src/scenes/04-paste.mjs`](https://github.com/quirq-ai/project-films/blob/main/liftoff/src/scenes/04-paste.mjs) · code · 3525 bytes

### 05-deploy.mjs

05 · Deploy. The real app page of the made-up app My App in the local run (10 Dec 2026,
stand-in docker and stand-in registry on loopback, see FACTS.md): first after deploy #6,
then deploy #7 with the build running, then deploy #7 verified. Three captures of the same
page, crossfaded where the run moved on.

[`liftoff/src/scenes/05-deploy.mjs`](https://github.com/quirq-ai/project-films/blob/main/liftoff/src/scenes/05-deploy.mjs) · code · 3792 bytes

### 06-history.mjs

06 · History. The real History table of My App in the local run, after deploy #7: seven
deploys kept on this computer, each with its result, start, duration, image and source
commit (public/app.js:484-505, README:3).

[`liftoff/src/scenes/06-history.mjs`](https://github.com/quirq-ai/project-films/blob/main/liftoff/src/scenes/06-history.mjs) · code · 3330 bytes

### 07-terminal.mjs

07 · From a terminal. Deploy #8 of My App, run from a terminal in the local run (11 Dec
2026, scratch copy of the repo, stand-in docker and registry; logs/cli-deploy-8.txt). The
lines are the real output, in order; "…" marks what is left out (the other checks lines,
Docker's own notes, the build lines, the full 64 hex digits).

[`liftoff/src/scenes/07-terminal.mjs`](https://github.com/quirq-ai/project-films/blob/main/liftoff/src/scenes/07-terminal.mjs) · code · 5925 bytes

### 09-the-vault.mjs

09 · The vault (night). The store plate (assets/plates/src/vault.mjs, from src/vault.js):
the push password, the AES-256-GCM seal, the sealed blob with the local run's own bytes, its
vault.json entry, the random IV, the key file, the folder that holds both, and the Windows
route.

[`liftoff/src/scenes/09-the-vault.mjs`](https://github.com/quirq-ai/project-films/blob/main/liftoff/src/scenes/09-the-vault.mjs) · code · 2426 bytes

### 10-four-steps.mjs

10 · Four steps (night).

[`liftoff/src/scenes/10-four-steps.mjs`](https://github.com/quirq-ai/project-films/blob/main/liftoff/src/scenes/10-four-steps.mjs) · code · 2561 bytes

### 11-the-proof.mjs

11 · The proof (night).

[`liftoff/src/scenes/11-the-proof.mjs`](https://github.com/quirq-ai/project-films/blob/main/liftoff/src/scenes/11-the-proof.mjs) · code · 2613 bytes

### 12-close.mjs

12 · Close. Dawn returns (the engine blends night back to paper) over the card from the
opening: the same three commands, and on "pasted" a stamp, PASTED ONCE, lands on them. The
card fades under the name as it draws its outline on "Liftoff" and fills; the tagline
arrives word by word as it is spoken; the repository's address follows, and the maker's
credit settles under it (Made by QuirqAI, with the quirq mark).

[`liftoff/src/scenes/12-close.mjs`](https://github.com/quirq-ai/project-films/blob/main/liftoff/src/scenes/12-close.mjs) · code · 5946 bytes

### _hook.mjs

The hook card: the three docker commands Launchpad shows for an app, exactly as the README
gives them (README:17-21, the made-up app my-app). 01 types them on; 02 and 12 bring the
same card back as a ghost. CSS and markup are made per scene so every rule stays scoped.
Notable exports: `hookCSS`, `hookHTML`, `CMDS`, `TERM`.

[`liftoff/src/scenes/_hook.mjs`](https://github.com/quirq-ai/project-films/blob/main/liftoff/src/scenes/_hook.mjs) · code · 2073 bytes

### _mount.mjs

A crop of a real capture in a mount. CROP is in the capture's 1x pixels (1600 wide; the 2x
file is used for sharpness), M is the mount on screen (x, y, w; the height follows the
crop). X and Y map capture pixels to screen pixels for callouts. The camera, if any, moves
the inner .cam wrapper, never the mount's clip. Notable exports: `mount`, `PL`, `PX`, `PY`.

[`liftoff/src/scenes/_mount.mjs`](https://github.com/quirq-ai/project-films/blob/main/liftoff/src/scenes/_mount.mjs) · code · 1446 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

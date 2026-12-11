<!-- quirq-wiki-generated repo=project-films dir=launchpad/src/scenes -->

# project-films / launchpad/src/scenes

Source: [launchpad/src/scenes](https://github.com/quirq-ai/project-films/tree/main/launchpad/src/scenes) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### 01-nothing-sent.mjs

01 · Nothing sent. The hook: `xo-launchpad app create my-app --port 3000 --dry-run` from the
LOCAL RUN (FACTS.md, F01), typed at once, then its real JSON preview.

[`launchpad/src/scenes/01-nothing-sent.mjs`](https://github.com/quirq-ai/project-films/blob/main/launchpad/src/scenes/01-nothing-sent.mjs) · code · 2405 bytes

### 02-this-is-xo-launchpad.mjs

02 · This is xo-launchpad. The hook card from 01 arrives as 01 left it, then sinks to a
ghost; the wordmark `$ xo-launchpad` (typeset in JetBrains Mono, as the xo film's `$ xo`)
draws its outline on "XO" and fills; the README's line (README.md:3) rises on "create"; the
two chapters arrive as tabs on "apps" (I) and "sign-in" (II). Provides a default export as
the module's public entry.

[`launchpad/src/scenes/02-this-is-xo-launchpad.mjs`](https://github.com/quirq-ai/project-films/blob/main/launchpad/src/scenes/02-this-is-xo-launchpad.mjs) · code · 4212 bytes

### 04-what-create-prints.mjs

04 · What create prints. The one EXAMPLE card: `xo-launchpad app create my-app --port 3000`
was never run against Launchpad, so its output here is the CLI's own formatter
(xo_launchpad.output.render, kind "created", output.py:47-81) on a made-up answer: my-app,
the tests' UUID, an example.com address, the guide's xxxxxxx names, sixteen dots for the
password (FACTS.md, F04).

[`launchpad/src/scenes/04-what-create-prints.mjs`](https://github.com/quirq-ai/project-films/blob/main/launchpad/src/scenes/04-what-create-prints.mjs) · code · 4552 bytes

### 05-one-release.mjs

05 · One release. The release plate (cli.py:452-476, wait_release at cli.py:344-357): the
two heads engrave first; the deploy POST and the release id it returns on "releases"; the
loop, every 2 s, on "wait" (the HUD turns to WAIT · SECONDS 600, cli.py:195); the four ends
one per word: READY in the accent on "ready", FAILED on "failed", REPLACED on "replaced",
TIMED OUT on "timed". Provides a default export as the module's public entry.

[`launchpad/src/scenes/05-one-release.mjs`](https://github.com/quirq-ai/project-films/blob/main/launchpad/src/scenes/05-one-release.mjs) · code · 2074 bytes

### 06-the-app-commands.mjs

06 · The app commands. An excerpt of the real `xo-launchpad --help` from the LOCAL RUN (its
"App commands" block, cli.py:108-112; "…" marks the lines left out).

[`launchpad/src/scenes/06-the-app-commands.mjs`](https://github.com/quirq-ai/project-films/blob/main/launchpad/src/scenes/06-the-app-commands.mjs) · code · 3612 bytes

### 08-xo-signs-you-in.mjs

08 · xo signs you in. The sign-in plate (cli.py:542-571, auth.py:1-19, client.py:70-140):
the four heads engrave first; the hand-off (`xo login xo --timeout 30`, the real dry run)
and xo saving its key on "hands"; the read (read only: a regular file, private, yours) on
"reads"; the check (GET /launchpad/apps) on "checks"; the settings file with only the
address, in the accent, on "keeps".

[`launchpad/src/scenes/08-xo-signs-you-in.mjs`](https://github.com/quirq-ai/project-films/blob/main/launchpad/src/scenes/08-xo-signs-you-in.mjs) · code · 2061 bytes

### 09-one-address.mjs

09 · One address. The address plate: the key and the approved address engrave first; the one
route, in the accent, on "approved" (client.py:154-160, 199-200); the NEVER line and the
redirect on the first "never" (client.py:177-179, 215-216); Docker on the second
(cli.py:389-393, output.py:1); the screen on the third ([redacted], client.py:163-174, 210,
231). Provides a default export as the module's public entry.

[`launchpad/src/scenes/09-one-address.mjs`](https://github.com/quirq-ai/project-films/blob/main/launchpad/src/scenes/09-one-address.mjs) · code · 2101 bytes

### 10-refused.mjs

10 · Refused. Two real refusals from the LOCAL RUN, made with a plainly made-up xo login so
the CLI had a shared key to protect, and the network denied (FACTS.md, F10). The long error
wraps at 80 columns, as the terminal did.

[`launchpad/src/scenes/10-refused.mjs`](https://github.com/quirq-ai/project-films/blob/main/launchpad/src/scenes/10-refused.mjs) · code · 3954 bytes

### 11-close.mjs

11 · Close. The hook card returns as a ghost, drifting back; three steps wait faintly from
the cut and light on their words (`app create` on "Create", `app deploy` on "deploy", `app
status` on "check"); the wordmark draws its outline on "XO" and fills (the HUD returns to
APP COMMANDS 23); the README's line (README.md:3) on "CLI", then the repo; the maker's
credit settles under them (MADE BY QuirqAI, with the q mark).

[`launchpad/src/scenes/11-close.mjs`](https://github.com/quirq-ai/project-films/blob/main/launchpad/src/scenes/11-close.mjs) · code · 6913 bytes

### _mount.mjs

Plate placement shared by the plate scenes: 1600x1000 at 0.9, its y 40 at screen y 150.
Notable exports: `PL`, `PX`, `PY`.

[`launchpad/src/scenes/_mount.mjs`](https://github.com/quirq-ai/project-films/blob/main/launchpad/src/scenes/_mount.mjs) · code · 266 bytes

### _term.mjs

Typeset terminal cards. The text is xo-launchpad's real output from the LOCAL RUN (FACTS.md:
the clone at cfbb2f1, a scratch venv, a new empty HOME, the network denied, COLUMNS=80),
copied character for character; "…" marks lines left out. F04's card is the one EXAMPLE: the
CLI's own formatter on made-up names. The hook card (01) returns as a ghost under the name
(02) and the close (11), so all three build it here with their own id prefix.

[`launchpad/src/scenes/_term.mjs`](https://github.com/quirq-ai/project-films/blob/main/launchpad/src/scenes/_term.mjs) · code · 6367 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

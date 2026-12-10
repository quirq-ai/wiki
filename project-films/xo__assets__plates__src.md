<!-- quirq-wiki-generated repo=project-films dir=xo/assets/plates/src -->

# project-films / xo/assets/plates/src

Source: [xo/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/xo/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`xo/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo/assets/plates/src/example.mjs) · code · 2455 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`xo/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo/assets/plates/src/keyed.mjs) · code · 1020 bytes

### keyfile.mjs

keyfile: ONE FILE. What `xo login` does with the key (cli.py:652-731, client.py:142-204,
FACTS.md chapter I, steps 8 and 9). Above, the check: a GET for a space id no space has,
through the xo server to XO, where 404 "Space not found" means the key works. Below, the
file: {"url", "key"} in ~/.config/xo/credentials, folder 0700, file 0600.

[`xo/assets/plates/src/keyfile.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo/assets/plates/src/keyfile.mjs) · code · 5158 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`xo/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo/assets/plates/src/lib.mjs) · code · 9082 bytes

### login.mjs

login: THE BROWSER LOGIN. `xo login` as a sequence plate (weblogin.py, server.py:1305-1376,
FACTS.md chapter I): four lifelines (the browser and the terminal on this machine, the xo
server at xo.quirq.dev, Clerk's sign-in) and eight keyed steps. Frame 04 draws K-1 to K-4
(ask, open, sign in, come back to 127.0.0.1); frame 05 draws K-5 to K-8 on the same sheet
(the code and verifier to the server, the swap with Clerk, the key, reused or new).

[`xo/assets/plates/src/login.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo/assets/plates/src/login.mjs) · code · 4788 bytes

### share.mjs

share: AN INVITE. `xo share space:dev bob` as a sequence plate (cli.py:1242-1262,
server.py:2215-2338, FACTS.md "Sharing"): ada's terminal, the xo server, Clerk (users by
name) and bob's shared list. Keyed: K-1 the request, K-2 the lookup, K-3 the invite and its
card (the accent), K-4 what is not in it, K-5 the answer, never sooner than 1.5 s.

[`xo/assets/plates/src/share.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo/assets/plates/src/share.mjs) · code · 5204 bytes

### space.mjs

space: A SPACE. What a space is and what `xo install` does with it (server.py:199, 2060,
2182-2211; workspace.py:1-10, 214-233; gitops.py:3-5, 76-79; FACTS.md chapter II). Left, the
record: a name, a rev, and up to ten projects, each at a ref. Right, the install: a folder
per GitHub repo at its ref, and .xo/state.json.

[`xo/assets/plates/src/space.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo/assets/plates/src/space.mjs) · code · 4725 bytes

_Generated 2026-12-10 21:30 UTC from `main`._

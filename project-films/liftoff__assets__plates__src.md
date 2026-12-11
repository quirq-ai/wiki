<!-- quirq-wiki-generated repo=project-films dir=liftoff/assets/plates/src -->

# project-films / liftoff/assets/plates/src

Source: [liftoff/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/liftoff/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`liftoff/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/liftoff/assets/plates/src/example.mjs) · code · 2455 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`liftoff/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/liftoff/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`liftoff/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/liftoff/assets/plates/src/lib.mjs) · code · 9082 bytes

### proof.mjs

proof: THE PROOF.

[`liftoff/assets/plates/src/proof.mjs`](https://github.com/quirq-ai/project-films/blob/main/liftoff/assets/plates/src/proof.mjs) · code · 5710 bytes

### steps.mjs

steps: FOUR STEPS. One deploy (src/pipeline.js:10-21, README:166-176): checks first, then
login, build, push and verify, each with what stops the deploy (README:170-174). Across the
top runs the password: piped from the vault into docker login over stdin, never on a command
line (pipeline.js:14, 92, 304; vault.js:16-17), and written into the push's own config.json
(docker.js:162-166, pipeline.js:347).

[`liftoff/assets/plates/src/steps.mjs`](https://github.com/quirq-ai/project-films/blob/main/liftoff/assets/plates/src/steps.mjs) · code · 7656 bytes

### vault.mjs

vault: THE VAULT. How Liftoff keeps a push password at rest (src/vault.js). On macOS and
Linux the password is sealed with AES-256-GCM (vault.js:90-104): a fresh 12-byte IV for
every save (vault.js:93), a 32-byte key made once in vault.key, mode 0600 (vault.js:71-82),
and the stored blob is IV, then the 16-byte auth tag, then the ciphertext (vault.js:96,
99-101), base64 in vault.json (vault.js:151).

[`liftoff/assets/plates/src/vault.mjs`](https://github.com/quirq-ai/project-films/blob/main/liftoff/assets/plates/src/vault.mjs) · code · 8900 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

<!-- quirq-wiki-generated repo=project-films dir=fabric-chat/assets/plates/src -->

# project-films / fabric-chat/assets/plates/src

Source: [fabric-chat/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/fabric-chat/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### chain.mjs

chain: THE CHAIN. Commons blocks 7 to 10 with their real hashes and previous hashes, as the
app's Blocks tab showed them (docs/screens/chat.png): each block names the hash of the one
before it (README.md:62). Under them, what a block's hash is made of
(server/decode.ts:91-98). The cards engrave first; the links (previous = the block before's
hash) are the accent, drawn on "names".

[`fabric-chat/assets/plates/src/chain.mjs`](https://github.com/quirq-ai/project-films/blob/main/fabric-chat/assets/plates/src/chain.mjs) · code · 5220 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`fabric-chat/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/fabric-chat/assets/plates/src/example.mjs) · code · 2455 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`fabric-chat/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/fabric-chat/assets/plates/src/keyed.mjs) · code · 1020 bytes

### ledgers.mjs

ledgers: ONE LEDGER PER WORKSPACE. The sandbox's two workspaces (network.json:46-57) as rows
and its three companies as columns, each column one company's peer. Commons is on all three
peers: a full copy each, 11 blocks with the same newest hash (docs/screens/network.png).
Deal room is on Aster's and Birch's peers only; Cedar's peer holds nothing of it, "not even
that the channel exists" (README.md:96).

[`fabric-chat/assets/plates/src/ledgers.mjs`](https://github.com/quirq-ai/project-films/blob/main/fabric-chat/assets/plates/src/ledgers.mjs) · code · 5542 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`fabric-chat/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/fabric-chat/assets/plates/src/lib.mjs) · code · 9082 bytes

### nodes.mjs

nodes: A NODE EACH. The sandbox's three made-up companies (network.json:17-44) as three
columns, each its own node: a certificate authority, a peer with its CouchDB, an orderer and
the chaincode, with the real host names from the app's Network tab
(docs/screens/network.png).

[`fabric-chat/assets/plates/src/nodes.mjs`](https://github.com/quirq-ai/project-films/blob/main/fabric-chat/assets/plates/src/nodes.mjs) · code · 6257 bytes

### send.mjs

send: PRESS SEND. What happens to a message, in the four steps the app's "Under the hood"
panel names (README.md:58,79; web/src/Ledger.tsx): signed with the author's key
(README.md:55), endorsed by peers (more than half of the companies, README.md:71), ordered
into a block by the Raft orderers (batch timeout 1 s, network.json:12), then checked and
committed by every peer.

[`fabric-chat/assets/plates/src/send.mjs`](https://github.com/quirq-ai/project-films/blob/main/fabric-chat/assets/plates/src/send.mjs) · code · 5866 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

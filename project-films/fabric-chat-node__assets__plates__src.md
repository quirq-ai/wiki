<!-- quirq-wiki-generated repo=project-films dir=fabric-chat-node/assets/plates/src -->

# project-films / fabric-chat-node/assets/plates/src

Source: [fabric-chat-node/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/fabric-chat-node/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`fabric-chat-node/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/fabric-chat-node/assets/plates/src/example.mjs) · code · 2455 bytes

### invite.mjs

invite: THE INVITATION. Two made-up companies share a workspace as README.md:78-99
describes: Aster Labs (the template's own example) starts it, Example Co is invited. Each
has an administrator and a node.

[`fabric-chat-node/assets/plates/src/invite.mjs`](https://github.com/quirq-ai/project-films/blob/main/fabric-chat-node/assets/plates/src/invite.mjs) · code · 5021 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`fabric-chat-node/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/fabric-chat-node/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`fabric-chat-node/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/fabric-chat-node/assets/plates/src/lib.mjs) · code · 9082 bytes

### order.mjs

order: ./chat up, IN ORDER. The template's folder (README.md:7-13) and the start order the
chat command runs (chat:134-154): prepare, then ca and couchdb, init, then peer, orderer and
chaincode, setup, then agent and app, then proxy with HTTPS. One-shot steps are hollow
markers ("run for a few seconds and stop", compose.yaml:8); the parts that stay up are
shaded.

[`fabric-chat-node/assets/plates/src/order.mjs`](https://github.com/quirq-ai/project-films/blob/main/fabric-chat-node/assets/plates/src/order.mjs) · code · 6117 bytes

### ports.mjs

ports: CLOSED, THEN THREE PORTS. One company's server with the template's own example names
(company.json: Aster Labs, aster.example). Inside, the ports the chat command never opens
(README.md:126: 7054, 5984, 7053, 9443, 8080) and the node's peer and orderer. As it comes
the node is closed to every other server (README.md:37): a wall (keyed K-wall, the scene
fades it).

[`fabric-chat-node/assets/plates/src/ports.mjs`](https://github.com/quirq-ai/project-films/blob/main/fabric-chat-node/assets/plates/src/ports.mjs) · code · 4904 bytes

### volumes.mjs

volumes: WHERE EVERY KEY IS KEPT. The server's eleven Docker volumes (compose.yaml:263-274,
README.md:196-210) beside the template's folder of five files (README.md:7-13). Keys are
made on the server and stay in volumes (README.md:15): the five that hold keys carry a key
glyph (ca: the root key; node: the nodes' keys; data: each person's private key, locked;
app: the key that unlocks those; proxy: the HTTPS key).

[`fabric-chat-node/assets/plates/src/volumes.mjs`](https://github.com/quirq-ai/project-films/blob/main/fabric-chat-node/assets/plates/src/volumes.mjs) · code · 3871 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

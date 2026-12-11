<!-- quirq-wiki-generated repo=project-films dir=lan/assets/plates/src -->

# project-films / lan/assets/plates/src

Source: [lan/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/lan/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### checks.mjs

checks: THREE CHECKS. Where lan checks identity (FACTS.md): lan-server asks Clerk who the
caller is before any change (server/auth.go:36-86, server/main.go:290-299: no token, 401);
Headscale's policy keeps each network to its own group (server/headscale.go:124-148); and
each peer asks WhoIs on every inbound connection (cli/up.go:154-173: 403 forbidden, or the
connection closed).

[`lan/assets/plates/src/checks.mjs`](https://github.com/quirq-ai/project-films/blob/main/lan/assets/plates/src/checks.mjs) · code · 3255 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`lan/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/lan/assets/plates/src/example.mjs) · code · 2455 bytes

### glyphs.mjs

Small engraved glyphs the lan plates share: a laptop, a terminal, a server, a padlock, a
socket (a port) and a gate. Each returns { main, det } arrays of SVG strings so a plate can
put outlines and detail on their own layers (or into a keyed group). Notable exports:
`laptop`, `terminal`, `server`, `padlock`, `socket`, `gate`, `box2`.

[`lan/assets/plates/src/glyphs.mjs`](https://github.com/quirq-ai/project-films/blob/main/lan/assets/plates/src/glyphs.mjs) · code · 3527 bytes

### groups.mjs

groups: ONE GROUP PER NETWORK. The policy lan-server writes into Headscale
(server/headscale.go:124-148): design-team is group:68sd6m, alice and bob inside it may
reach each other; carol, in another network (the project's e2e test), sees no one in it.
Drawn in the right part of the sheet: the scene sets the real policy beside it on the left.

[`lan/assets/plates/src/groups.mjs`](https://github.com/quirq-ai/project-films/blob/main/lan/assets/plates/src/groups.mjs) · code · 3773 bytes

### join.mjs

join: JOINING. `lan join <code>` as a sequence plate (server/main.go:136-166 and 209-242,
server/headscale.go:84-98): Bob, lan-server with its state.json, and Headscale.

[`lan/assets/plates/src/join.mjs`](https://github.com/quirq-ai/project-films/blob/main/lan/assets/plates/src/join.mjs) · code · 6530 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`lan/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/lan/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`lan/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/lan/assets/plates/src/lib.mjs) · code · 9082 bytes

### link.mjs

link: the title sheet. Two machines, alice's and bob's, with the private link between them
drawn as a graduated arch over the name (their addresses are the LOCAL RUN's). The scene
sets the wordmark under the arch. The arch is the accent. node assets/plates/src/link.mjs.

[`lan/assets/plates/src/link.mjs`](https://github.com/quirq-ai/project-films/blob/main/lan/assets/plates/src/link.mjs) · code · 2789 bytes

### path.mjs

path: THE PATH. What happens when Bob runs `curl localhost:8080` (cli/up.go:244-329 on his
side, cli/up.go:154-227 on Alice's): his connect listener on 127.0.0.1:8080, his tsnet node,
the manifest on :7000, the WireGuard path (direct, or through the relay), Alice's node, the
WhoIs check, and her dev server on 127.0.0.1:3000. The two machines engrave first; the flow
draws on in keyed groups as the narrator names each part. K-direct is the accent.

[`lan/assets/plates/src/path.mjs`](https://github.com/quirq-ai/project-films/blob/main/lan/assets/plates/src/path.mjs) · code · 7158 bytes

### process.mjs

process: INSIDE lan up. One machine in section (README.md:11, DESIGN.md:50,
cli/up.go:87-187): the `lan up` process holds its own tsnet node, WireGuard included, and
serves the manifest and the shares itself; the operating system is asked for neither root
nor a system VPN. Drawn in the right part of the sheet; the scene sets the two real `lan up`
outputs on the left.

[`lan/assets/plates/src/process.mjs`](https://github.com/quirq-ai/project-films/blob/main/lan/assets/plates/src/process.mjs) · code · 3562 bytes

### stack.mjs

stack: UNDERNEATH. The deployment (deploy/README.md:3-8, deploy/docker-compose.yml,
deploy/Caddyfile, deploy/headscale/config.yaml:14-27) as an engraved section: one server
running Caddy (TLS) in front of lan-server (its one state.json) and Headscale (the control
plane, with its own DERP relay and STUN on udp/3478); the lan CLI on each machine; the
WireGuard path between the machines, which does not pass through the server.

[`lan/assets/plates/src/stack.mjs`](https://github.com/quirq-ai/project-films/blob/main/lan/assets/plates/src/stack.mjs) · code · 6310 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

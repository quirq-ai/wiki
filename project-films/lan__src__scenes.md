<!-- quirq-wiki-generated repo=project-films dir=lan/src/scenes -->

# project-films / lan/src/scenes

Source: [lan/src/scenes](https://github.com/quirq-ai/project-films/tree/main/lan/src/scenes) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### 01-hook.mjs

01 · Hook. The README's own example, run for real (LOCAL RUN): two terminals, alice sharing
her dev server and bob connected to it. Bob's curl is typed at once and alice's page comes
back on "gets"; a leader runs from bob's localhost:8080 to alice's port 3000, and her card
lights on "Alice". The HUD counts the network's two members. Provides a default export as
the module's public entry.

[`lan/src/scenes/01-hook.mjs`](https://github.com/quirq-ai/project-films/blob/main/lan/src/scenes/01-hook.mjs) · code · 3867 bytes

### 02-this-is-lan.mjs

02 · This is lan. The title sheet: alice's and bob's machines engrave, the name is typeset
under the arch (outline, then ink) on "lan", the arch itself (the private link, the accent)
draws on "networks", the dek on "private", the seven commands of `lan help` (real output,
cli/main.go:12-25) come up one by one as the HUD counts them, and the two things it shares
land on "port" and "folder". Provides a default export as the module's public entry.

[`lan/src/scenes/02-this-is-lan.mjs`](https://github.com/quirq-ai/project-films/blob/main/lan/src/scenes/02-this-is-lan.mjs) · code · 4162 bytes

### 04-create.mjs

04 · Create. `lan create design-team` from the LOCAL RUN, typed at once; the network's line
on "Alice", with a leader to its id on "network"; the invite lines on "invite", the code
annotated (16 random bytes, server/main.go:247-253); "(24h, single use)" underlined on
"person" and the caption block (24 hours) on "good". `lan networks` beside it shows alice as
the owner of a network of one (the HUD: MEMBERS 1).

[`lan/src/scenes/04-create.mjs`](https://github.com/quirq-ai/project-films/blob/main/lan/src/scenes/04-create.mjs) · code · 3678 bytes

### 05-join.mjs

05 · Join. The join plate (server/main.go:136-166, 209-242): Bob, lan-server with its
state.json, Headscale. The heads engrave first; the request draws on "joins" (the HUD turns
to MEMBERS 2), the hash on "hash", the invite marked used on "used", the Headscale user and
the policy on "Headscale", the five minute key (the accent) on "mint", and the answer, saved
as net.json, after "key". Values from the LOCAL RUN.

[`lan/src/scenes/05-join.mjs`](https://github.com/quirq-ai/project-films/blob/main/lan/src/scenes/05-join.mjs) · code · 2360 bytes

### 06-one-group.mjs

06 · One group. Headscale's policy as lan-server wrote it (LOCAL RUN, `headscale policy get`
after the join, printed whole), beside the groups plate. The rule lights on "policy";
group:68sd6m is underlined, and the wall drawn, on "group"; the two members on "Members";
accept and the link (the accent) on "each"; and carol, from the project's e2e test, refused
on "else". Provides a default export as the module's public entry.

[`lan/src/scenes/06-one-group.mjs`](https://github.com/quirq-ai/project-films/blob/main/lan/src/scenes/06-one-group.mjs) · code · 4085 bytes

### 08-go-online.mjs

08 · Go online. `lan up` on both sides, from the LOCAL RUN: alice shares web and assets on
"each", bob connects to both on "runs"; each roster then shows the other online, direct.
Beside them the process plate: the node with WireGuard inside the program (the accent) on
"WireGuard", what the process serves on "itself", root and a system VPN struck on "root" and
"VPN" (README.md:11). Provides a default export as the module's public entry.

[`lan/src/scenes/08-go-online.mjs`](https://github.com/quirq-ai/project-films/blob/main/lan/src/scenes/08-go-online.mjs) · code · 3934 bytes

### 09-the-path.mjs

09 · The path.

[`lan/src/scenes/09-the-path.mjs`](https://github.com/quirq-ai/project-films/blob/main/lan/src/scenes/09-the-path.mjs) · code · 2286 bytes

### 10-a-folder.mjs

10 · A folder. Bob's curls into alice's folder share (LOCAL RUN, localhost:8081), each group
of lines bracketed as it is named: the listing and a file on "read" (GET and HEAD only,
cli/up.go:202-205); a PUT refused with 405 "read-only share" on "written" (the accent); a
path climbing out with ../ answered 404 on "nothing" (os.OpenRoot, cli/up.go:196). "…" marks
lines left out (headers, the listing's head and tail).

[`lan/src/scenes/10-a-folder.mjs`](https://github.com/quirq-ai/project-films/blob/main/lan/src/scenes/10-a-folder.mjs) · code · 5263 bytes

### 12-three-checks.mjs

12 · Three checks. Night. Three doors engrave; each one's check is written on as it is
named: lan-server's Clerk token check on "server" (server/auth.go, 401), Headscale's one
group per network on "Headscale's" (server/headscale.go), and each peer's WhoIs on "each"
(the accent; cli/up.go:155-170, 403). On "connection" the peer's padlock clicks: every
connection. Provides a default export as the module's public entry.

[`lan/src/scenes/12-three-checks.mjs`](https://github.com/quirq-ai/project-films/blob/main/lan/src/scenes/12-three-checks.mjs) · code · 2399 bytes

### 13-kick.mjs

13 · Kick. Night. The LOCAL RUN's kick: `lan kick bob` answers on "kicks" (the HUD drops to
MEMBERS 1); bob's roster empties on "out"; his curl to localhost:8080 gets nothing on
"access"; the caption block gives the measured time, 1.05 s from the kick to his first
failed request, on "second"; and his old code, tried again, is refused on "cannot". Provides
a default export as the module's public entry.

[`lan/src/scenes/13-kick.mjs`](https://github.com/quirq-ai/project-films/blob/main/lan/src/scenes/13-kick.mjs) · code · 4508 bytes

### 14-the-stack.mjs

14 · The stack. Night. The deploy (deploy/docker-compose.yml, deploy/Caddyfile): two laptops
running lan, one server with Caddy, lan-server and Headscale. The two Go programs are marked
on "programs", state.json on "JSON", Headscale's part on "Headscale", its own relay (the
accent) on "relay", the peers' direct line after it, and the one server on "server".

[`lan/src/scenes/14-the-stack.mjs`](https://github.com/quirq-ai/project-films/blob/main/lan/src/scenes/14-the-stack.mjs) · code · 3409 bytes

### 15-close.mjs

15 · Close. Dawn returns (the engine blends night back to paper) over the opening's reply, a
ghost this time: bob's localhost:8080 and alice's page. The name draws its outline on "lan"
and fills; the tagline lands on its words ("port", "folder", "team", then "no one else");
the repository's address settles under it, then the maker's credit (Made by QuirqAI, with
the quirq mark). Then stillness while the music resolves.

[`lan/src/scenes/15-close.mjs`](https://github.com/quirq-ai/project-films/blob/main/lan/src/scenes/15-close.mjs) · code · 5956 bytes

### _mount.mjs

Plate placement shared by the plate scenes: 1600x1000 at 0.9, its y 40 at screen y 150. PX
and PY map plate coordinates to the screen, for anything a scene lays over a plate. Notable
exports: `PL`, `PX`, `PY`.

[`lan/src/scenes/_mount.mjs`](https://github.com/quirq-ai/project-films/blob/main/lan/src/scenes/_mount.mjs) · code · 352 bytes

### _run.mjs

The LOCAL RUN's real output (localrun/, copied from the run on 11 Dec 2026; FACTS.md), read
at build time so every terminal card is the run's own text. `out("01-create")` is the output
of that step as lines; `log("alice-up")` a `lan up` log as lines. Notable exports: `out`,
`log`, `short`.

[`lan/src/scenes/_run.mjs`](https://github.com/quirq-ai/project-films/blob/main/lan/src/scenes/_run.mjs) · code · 817 bytes

### _term.mjs

Typeset terminal cards. Every line is real output from the LOCAL RUN on this Mac (FACTS.md),
copied character for character; "…" marks lines left out, and invite codes are cut short the
README's way (lan_koq7w3…). Placement is by absolute pixels so callouts can find a line.
Notable exports: `geom`, `termCard`, `termCss`.

[`lan/src/scenes/_term.mjs`](https://github.com/quirq-ai/project-films/blob/main/lan/src/scenes/_term.mjs) · code · 3261 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

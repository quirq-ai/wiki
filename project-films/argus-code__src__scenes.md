<!-- quirq-wiki-generated repo=project-films dir=argus-code/src/scenes -->

# project-films / argus-code/src/scenes

Source: [argus-code/src/scenes](https://github.com/quirq-ai/project-films/tree/main/argus-code/src/scenes) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### 01-transcripts.mjs

01 · Transcripts (open). The hook: the files the agents already write. The plate engraves
the two trees Argus reads (~/.claude/projects and ~/.codex/sessions); its accent, line 10 of
the session file, draws on "transcript" and leads to a code card: that line, trimmed, from
the made-up LOCAL RUN session (localrun/make-sessions.py). On "turn", "tool" and "token" the
card marks the parts the narrator names.

[`argus-code/src/scenes/01-transcripts.mjs`](https://github.com/quirq-ai/project-films/blob/main/argus-code/src/scenes/01-transcripts.mjs) · code · 4987 bytes

### 02-this-is-argus.mjs

02 · This is Argus. The live site (krishbhimani.github.io/argus, captured 11 Dec 2026): its
top, the name and the headline, ringed on "Argus". On "shows" the top lifts away and the
site's own picture of the dashboard rises under it (the maker's screenshot, as the site
shows it); "actually did" is underlined in the headline on "actually", and the estimated
cost tile is boxed on "cost".

[`argus-code/src/scenes/02-this-is-argus.mjs`](https://github.com/quirq-ai/project-films/blob/main/argus-code/src/scenes/02-this-is-argus.mjs) · code · 3965 bytes

### 04-the-write-path.mjs

04 · The write path. The pipeline plate: the transcripts engrave first; the watcher draws on
"watcher" and its hand sweeps while the narrator says the files grow; the adapters on
"adapter"; the rows on "rows", with three rows of the LOCAL RUN's turns table magnified
(turn 5 marked); SQLite, the accent, on "SQLite". Provides a default export as the module's
public entry.

[`argus-code/src/scenes/04-the-write-path.mjs`](https://github.com/quirq-ai/project-films/blob/main/argus-code/src/scenes/04-the-write-path.mjs) · code · 2745 bytes

### 05-kept.mjs

05 · Kept. Claude Code keeps transcripts 30 days by default (cleanupPeriodDays; Claude Code
docs, read 11 Dec 2026); Argus keeps the rows. The files engrave first along a 120-day axis;
the older nine are struck on "deletes" and fade; the 30-day bracket draws on "thirty";
Argus's ledger of rows, the accent, draws on "keeps", and its notes on "good". Provides a
default export as the module's public entry.

[`argus-code/src/scenes/05-kept.mjs`](https://github.com/quirq-ai/project-films/blob/main/argus-code/src/scenes/05-kept.mjs) · code · 2823 bytes

### 06-one-turn-priced.mjs

06 · One turn, priced. The price plate, exactly as pricing/compute.py prices a turn, with
claude-opus-5-5's rates from the bundled table dated 2026-10-04 and the counts of turn 5 of
the made-up session. The header and columns engrave first; each row draws on its word (fresh
input, output, cache reads, cache writes); the formula lands on "rates"; the sum, $0.042,
the accent, on "million". Provides a default export as the module's public entry.

[`argus-code/src/scenes/06-one-turn-priced.mjs`](https://github.com/quirq-ai/project-films/blob/main/argus-code/src/scenes/06-one-turn-priced.mjs) · code · 2350 bytes

### 07-the-same-turn.mjs

07 · The same turn. LOCAL RUN (Argus 0.7.0 at 24328e6, HOME a scratch folder of made-up
sessions, port 47821): the session's Timeline, turn 5 expanded. A marker runs down turn 5 on
"same"; $0.042 is ringed on "four"; its counts are boxed on "Tokens"; the note on
"estimates" names the price table the cost came from. Provides a default export as the
module's public entry.

[`argus-code/src/scenes/07-the-same-turn.mjs`](https://github.com/quirq-ai/project-films/blob/main/argus-code/src/scenes/07-the-same-turn.mjs) · code · 3118 bytes

### 09-session-shape.mjs

09 · Session shape (night). LOCAL RUN: the made-up session's Overview, tiles, session shape
and cumulative cost. The bars are boxed on "tokens", the cost line on "cost", and on
"failed" turn 8's red bar is ringed and tied to the Tool errors tile ("first at turn #8").
Provides a default export as the module's public entry.

[`argus-code/src/scenes/09-session-shape.mjs`](https://github.com/quirq-ai/project-films/blob/main/argus-code/src/scenes/09-session-shape.mjs) · code · 3274 bytes

### 10-sub-agents.mjs

10 · Sub-agents (night). LOCAL RUN with transcript indexing switched on (it powers "Task
given"): the made-up session's Sub-agents tab, sub-agent #3 selected (two failing Bash
calls). The list is boxed on "Sub-agents", #3's cost tile on "cost", and its task, as it was
given (a made-up demo task), on "task". Provides a default export as the module's public
entry.

[`argus-code/src/scenes/10-sub-agents.mjs`](https://github.com/quirq-ai/project-films/blob/main/argus-code/src/scenes/10-sub-agents.mjs) · code · 3026 bytes

### 11-detectors.mjs

11 · Detectors (night). The detectors plate: the clock's hand turns on "ten minutes"; the
last 7 days (accent) draw on "last week" and the 28 days before on "four weeks"; each
detector's lane on its word (tool errors, spending, cache hits).

[`argus-code/src/scenes/11-detectors.mjs`](https://github.com/quirq-ai/project-films/blob/main/argus-code/src/scenes/11-detectors.mjs) · code · 3789 bytes

### 12-one-machine.mjs

12 · One machine (night). The machine plate: the boundary, the accent, draws on "machine"
(the HUD's LOCAL badge glows); the browser on loopback on "localhost" (the HUD padlock
closes); the refused way out on "sends no telemetry", with the one manual exception, `argus
pricing refresh`; the one file on "file". Under it, the real start log of the LOCAL RUN
(HOME a scratch folder of made-up sessions), its last line marked on "localhost".

[`argus-code/src/scenes/12-one-machine.mjs`](https://github.com/quirq-ai/project-films/blob/main/argus-code/src/scenes/12-one-machine.mjs) · code · 4958 bytes

### 13-close.mjs

13 · Close. Dawn returns over a ghost of the open's transcripts plate. The product's own
mark (assets/logo.svg at 24328e6, copied as a capture) settles on "Argus" while the name
draws its outline and fills; the tagline, the site's own words, lands on "local-first"; the
address follows the last word, then the maker's credit from the LICENSE and pyproject.toml,
and the fork it is. Then stillness while the music resolves.

[`argus-code/src/scenes/13-close.mjs`](https://github.com/quirq-ai/project-films/blob/main/argus-code/src/scenes/13-close.mjs) · code · 5466 bytes

### _mount.mjs

A crop of a real capture in a mount. CROP is in the capture's 1x pixels (1600 wide; the 2x
file is used for sharpness), M is the mount on screen (x, y, w; the height follows the
crop). X and Y map capture pixels to screen pixels for callouts. The camera, if any, moves
the inner .cam wrapper, never the mount's clip. Notable exports: `mount`, `PL`, `PX`, `PY`.

[`argus-code/src/scenes/_mount.mjs`](https://github.com/quirq-ai/project-films/blob/main/argus-code/src/scenes/_mount.mjs) · code · 1419 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

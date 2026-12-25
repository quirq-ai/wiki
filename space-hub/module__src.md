<!-- quirq-wiki-generated repo=space-hub dir=module/src -->

# space-hub / module/src

Source: [module/src](https://github.com/quirq-ai/space-hub/tree/main/module/src) in [space-hub](https://github.com/quirq-ai/space-hub).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### chat.ts

Chat turns saved from the app: one JSON line per turn appended to `<conversation>.log.jsonl`
beside a conversation file, committed to the project's default branch. This is the format
open-chat's hub backend writes, so either can read the other's chats. The reducer
(append_chat in index.ts) runs it as one transaction, so two writers cannot race.

[`module/src/chat.ts`](https://github.com/quirq-ai/space-hub/blob/main/module/src/chat.ts) · code · 10644 bytes

### code.ts

The app's code views as JSON: branches and tags, a folder or file at any ref, history, one
commit with its diffs, and every path of a project (for search). They reuse the git helpers
of the server-rendered pages (ui.ts), so both views of a project always agree.

[`module/src/code.ts`](https://github.com/quirq-ai/space-hub/blob/main/module/src/code.ts) · code · 9928 bytes

### deps.ts

A project's DEPS file: the other repositories it pins, by path, each to a commit. Workspaces
that coordinate several repositories keep one at their root, as an ordered JSON object: {
"<path>": { "url": "https://github.com/<owner>/<repo>", "commit-hash": "<40 hex>" }, .

[`module/src/deps.ts`](https://github.com/quirq-ai/space-hub/blob/main/module/src/deps.ts) · code · 7128 bytes

### diff.ts

Line diffs for the web UI: Myers' O(ND) algorithm plus unified hunks. Notable exports:
`diffLines`, `toHunks`, `EQUAL`, `DELETE`, `INSERT`, `Op`, `Hunk`.

[`module/src/diff.ts`](https://github.com/quirq-ai/space-hub/blob/main/module/src/diff.ts) · code · 3275 bytes

### explain.ts

Repo rooms: an open explainer and a group chat for any public GitHub repository. Opening
hub.quirq.dev/gh/<owner>/<repo> makes the project `<explain space>/<owner>.<repo>` (the web
service checks the repository is public, then calls open_repo_room as the hub admin). The
project holds only the room: SPACE.md, Chat/general (the group chat) and Chat/explainer (the
explanation). The code stays on GitHub, where agents read it.

[`module/src/explain.ts`](https://github.com/quirq-ai/space-hub/blob/main/module/src/explain.ts) · code · 3602 bytes

### guide.ts

The hub's guide: get started in five steps, the words it uses, then one section per thing
people do (work together, agents, GitHub, plain git) and what to do when something goes
wrong. One source for both the full page (/-/guide) and the short version at the top of the
module's home page. Keep it plain and short; the README has the rest.

[`module/src/guide.ts`](https://github.com/quirq-ai/space-hub/blob/main/module/src/guide.ts) · code · 12330 bytes

### howto.ts

Pieces for pages that show how to do something: command blocks, numbered steps, and the ways
to sign in. One source for the guide (module) and the web service's sign-in and sign-up
pages, so they never disagree. They are drawn with the app's classes (style.ts);
/-/app/copy.js adds the copy button to every .command.

[`module/src/howto.ts`](https://github.com/quirq-ai/space-hub/blob/main/module/src/howto.ts) · code · 5758 bytes

### index.ts

spacehub: GitHub-shaped git hosting where the database is the server. The hub has GitHub's
two levels.

[`module/src/index.ts`](https://github.com/quirq-ai/space-hub/blob/main/module/src/index.ts) · code · 103875 bytes

### markdown.ts

A small, safe Markdown renderer for READMEs and .md files. Everything is escaped first; raw
HTML in the source is shown as text, and links only keep http(s), mailto, #anchors or paths
inside the repository. Notable exports: `renderMarkdown`, `Resolve`.

[`module/src/markdown.ts`](https://github.com/quirq-ai/space-hub/blob/main/module/src/markdown.ts) · code · 5892 bytes

### protocol.ts

The client protocol: what a spacehub CLI and the hub it talks to must agree on. The CLI asks
for it (the client_protocol procedure) whenever it connects, and stops with an "update it"
message on a mismatch instead of failing on a table it cannot read. Bump PROTOCOL when a
change breaks clients built before it: a table, column, reducer or procedure they use is
renamed, removed or changes type, or a table gains a column.

[`module/src/protocol.ts`](https://github.com/quirq-ai/space-hub/blob/main/module/src/protocol.ts) · code · 988 bytes

### roomfiles.ts

The files a repo room starts with (explain.ts): README, SPACE.md (its goal, rules and
routines), the group chat in Chat/general and the explainer channel whose one-pager agents
write. Notable exports: `roomFiles`.

[`module/src/roomfiles.ts`](https://github.com/quirq-ai/space-hub/blob/main/module/src/roomfiles.ts) · code · 3095 bytes

### sha1.ts

Streaming SHA-1, used to verify that every uploaded git object really has the id it claims.
The module runtime has no crypto library, so this is a plain implementation of FIPS 180-1.
Notable exports: `objectHeader`, `Sha1`.

[`module/src/sha1.ts`](https://github.com/quirq-ai/space-hub/blob/main/module/src/sha1.ts) · code · 2987 bytes

### space.ts

SPACE.md: what a project is for, at its root. Its goal, the outcomes that show the goal is
met (a Markdown task list), who owns it, the rules and routines everyone (people and agents)
follows, and, on a template, when to start from it. The app shows it above everything else,
so a space opens on its goal and how far along it is, and cards show the same in one line.

[`module/src/space.ts`](https://github.com/quirq-ai/space-hub/blob/main/module/src/space.ts) · code · 10168 bytes

### spacetemplate.ts

The built-in template every hub offers: a goal space, the shape quirq/quirq grew into. One
goal and the outcomes that prove it (SPACE.md), channels that each deliver one output
(Chat/), and rules and routines an agent follows to keep it moving with little help.
Placeholders are filled when a project starts from it (space.ts, instantiate). Notable
exports: `BUILTIN_TEMPLATE`, `BUILTIN_TITLE`, `BUILTIN_ABOUT`, `BUILTIN_FILES`.

[`module/src/spacetemplate.ts`](https://github.com/quirq-ai/space-hub/blob/main/module/src/spacetemplate.ts) · code · 6705 bytes

### store.ts

Reading git data back out of the tables; shared by the push rules and the web UI. Notable
exports: `objectKey`, `refKey`, `memberKey`, `roleKey`, `spaceFor`, `projectFor`,
`ownsSpace`, `inSpace`, and 12 more.

[`module/src/store.ts`](https://github.com/quirq-ai/space-hub/blob/main/module/src/store.ts) · code · 5402 bytes

### style.ts

Look and page shell shared by the module's web UI and the web service (sign in, sign up,
import), so both halves of the site match. Notable exports: `shell`, `esc`, `CSS`, `Frame`,
`Current`, `PAGE_CSP`.

[`module/src/style.ts`](https://github.com/quirq-ai/space-hub/blob/main/module/src/style.ts) · code · 23861 bytes

### ui.ts

The web UI: a GitHub-like view of everything in the database, rendered to HTML inside the
module. Pages work without JavaScript; behind the server's proxy, live pages (home, spaces,
projects) also load /-/live.js, which swaps in each new rendering the web service streams
when their data changes.

[`module/src/ui.ts`](https://github.com/quirq-ai/space-hub/blob/main/module/src/ui.ts) · code · 78748 bytes

### workspace.ts

The workspace API: the hub as one tree of folders and files, as JSON, for the app the web
service serves at /, /<space> and /<space>/<project>. It speaks open-chat's snapshot format,
so the app renders conversations, collections, feeds, documents and previews exactly as
open-chat does.

[`module/src/workspace.ts`](https://github.com/quirq-ai/space-hub/blob/main/module/src/workspace.ts) · code · 45960 bytes

_Generated 2026-12-25 12:45 UTC from `main`._

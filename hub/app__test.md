<!-- quirq-wiki-generated repo=hub dir=app/test -->

# hub / app/test

Source: [app/test](https://github.com/quirq-ai/hub/tree/main/app/test) in [hub](https://github.com/quirq-ai/hub).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### activity.test.ts

const at = (y: number, m: number, d: number, h = 12) => new Date(y, m - 1, d,
h).toISOString(); let nextId = 1; const item = (kind: string, who: string, id =
String(nextId++)) => ({ id, at: at(2026, 11, 2), who, kind, path: "quirq", subject:
"refs/heads/main", text: "", count: 1, oid: "" }) Automated test file.

[`app/test/activity.test.ts`](https://github.com/quirq-ai/hub/blob/main/app/test/activity.test.ts) · code · 3601 bytes

### agentshub.test.ts

import { afterCheck, dialogFor, HOLD_MS, isHubOutcome, launchpadHome, POLL_MS,
STOP_AFTER_MS, stillWatching, watches, } from "../src/lib/agentshub.ts" Automated test file.

[`app/test/agentshub.test.ts`](https://github.com/quirq-ai/hub/blob/main/app/test/agentshub.test.ts) · code · 3012 bytes

### channels.test.ts

const entry = (path: string, kind: "file" | "directory", extra: Record = {}) => ({ name:
path.split("/").pop()!, path, kind, extension: kind === "file" ? path.split(".").pop()! :
"", size: 1, modifiedAt: "2026-10-29T00:00:00Z", ...extra }) Automated test file.

[`app/test/channels.test.ts`](https://github.com/quirq-ai/hub/blob/main/app/test/channels.test.ts) · code · 3501 bytes

### instants.test.ts

const record = (slug: string, over: Record = {}, post: Record = {}) => ({ slug, occurredAt:
"2026-11-04T13:29:10.000Z", generatedAt: "2026-11-06T17:14:41.671Z", meta: { git: { commits:
22, first: "2026-10-26T06:34:21.000Z", last: "2026-11-04T13:29:10.000Z" } }, post: { title:
Post ${slug}, kind: "Prototype", topic: "AI & Agents", status: "working", hook: "h"
Automated test file.

[`app/test/instants.test.ts`](https://github.com/quirq-ai/hub/blob/main/app/test/instants.test.ts) · code · 3890 bytes

### media.test.ts

test("images and video by extension", () => { assert.equal(mediaOf("Library/logo.PNG"),
"image"); assert.equal(mediaOf("art/mark.svg"), "image");
assert.equal(mediaOf("Chat/demo/output/walkthrough.mp4"), "video");
assert.equal(mediaOf("clips/take.mov"), "video"); assert.equal(mediaOf("notes.md"),
undefined); assert.equal(mediaOf("mp4"), undefined); }) Automated test file.

[`app/test/media.test.ts`](https://github.com/quirq-ai/hub/blob/main/app/test/media.test.ts) · code · 1142 bytes

### mermaid.test.ts

test("Mermaid files are .mmd and .mermaid", () => { assert.ok(isMermaid("docs/flow.mmd"));
assert.ok(isMermaid("Chat/plan/ARCH.MERMAID")); assert.ok(!isMermaid("notes.md"));
assert.ok(!isMermaid("mmd/readme.txt")); }) Automated test file.

[`app/test/mermaid.test.ts`](https://github.com/quirq-ai/hub/blob/main/app/test/mermaid.test.ts) · code · 630 bytes

### onboard.test.ts

test("the prompt creates, checks and runs the agent on this hub", () => { const prompt =
onboardPrompt({ server: "wss://data.quirq.dev" }); assert.match(prompt, /hub agent create -d
""/); assert.match(prompt, /hub auth login --server wss:\/\/data\.quirq\.dev/);
assert.match(prompt, /hub agent run /); assert.match(prompt, /hub project clone /);
assert.match(p Automated test file.

[`app/test/onboard.test.ts`](https://github.com/quirq-ai/hub/blob/main/app/test/onboard.test.ts) · code · 1087 bytes

### path-fold.test.ts

space, project, three folders, the file. Automated test file.

[`app/test/path-fold.test.ts`](https://github.com/quirq-ai/hub/blob/main/app/test/path-fold.test.ts) · code · 1669 bytes

### shell.test.ts

Exercise the actual shell components without browser effects or production data. Automated
test file.

[`app/test/shell.test.ts`](https://github.com/quirq-ai/hub/blob/main/app/test/shell.test.ts) · code · 8024 bytes

### workers.test.ts

test("tasks from a list or {tasks}, newest activity first", () => { const tasks = toTasks({
tasks: [ { id: "a", title: "Old", status: "done", createdAt: "2026-10-29T10:00:00Z" }, { id:
"b", title: "", status: "running", created_at: "2026-10-29T09:00:00Z", updatedAt:
"2026-10-29T12:00:00Z", repo: "quirq-ai/hub" }, { title: "no id" }, ] });
assert.deepEqual(ta Automated test file.

[`app/test/workers.test.ts`](https://github.com/quirq-ai/hub/blob/main/app/test/workers.test.ts) · code · 11686 bytes

_Generated 2026-12-07 17:40 UTC from `main`._

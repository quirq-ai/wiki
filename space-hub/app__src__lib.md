<!-- quirq-wiki-generated repo=space-hub dir=app/src/lib -->

# space-hub / app/src/lib

Source: [app/src/lib](https://github.com/quirq-ai/space-hub/tree/main/app/src/lib) in [space-hub](https://github.com/quirq-ai/space-hub).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### activity.ts

/** What someone connected is doing, by presence mode. */ export const MODES: Record = {
watch: "watching", sync: "syncing", autosync: "editing", agent: "running", app: "in the app"
} Notable exports: `dayOf`, `keepActivity`, `liveRows`, `mergeActivity`, `joinsPush`,
`groupActivity`, `MODES`, `FILTERS`, and 2 more.

[`app/src/lib/activity.ts`](https://github.com/quirq-ai/space-hub/blob/main/app/src/lib/activity.ts) · code · 5001 bytes

### agentshub.ts

"Connect Agents Hub" in Settings (pages/runners.tsx): which dialog to show after the button,
and how the dialog watches for a new hub. Pure, so the rules that keep it from running on
are tested (test/agentshub.test.ts). Notable exports: `dialogFor`, `afterCheck`,
`launchpadHome`, `START`, `CHECK`, `CANCEL`, `POLL_MS`, `HOLD_MS`, and 7 more.

[`app/src/lib/agentshub.ts`](https://github.com/quirq-ai/space-hub/blob/main/app/src/lib/agentshub.ts) · code · 3548 bytes

### channels.ts

/** * Chat as channels, the way quirq lays it out: Chat// holds a * README (its "## Input"
and "## Output format"), a conversation chat.json * with the hub's chat.log.jsonl beside it,
inputs/, output/, and * sub-channels one level down in the same shape. Agents and people get
* channels named after them.

[`app/src/lib/channels.ts`](https://github.com/quirq-ai/space-hub/blob/main/app/src/lib/channels.ts) · code · 5310 bytes

### chat-log.ts

/** A chat turn saved on the hub: one JSON object per line of .log.jsonl. */ export type
ChatTurn = DemoMessage & { author?: string; time?: string } Notable exports: `chatLogPath`,
`parseTurn`, `parseChatLog`, `chatLogLine`, `ChatTurn`, `MAX_TURNS_PER_REQUEST`.

[`app/src/lib/chat-log.ts`](https://github.com/quirq-ai/space-hub/blob/main/app/src/lib/chat-log.ts) · code · 2999 bytes

### chat-place.ts

/** * Where a place's one chat lives (module/src/index.ts chatOf agrees): an * org's at the
root of /chat, an agent's in its home project, a * project's in Chat/chat.json, or at the
root of a project named chat. * Builders' own spaces have none. */ export function
chatPlace(place: Place, kind = ""): { place: Place; path: string } | null { if
(place.project) Notable exports: `chatPlace`.

[`app/src/lib/chat-place.ts`](https://github.com/quirq-ai/space-hub/blob/main/app/src/lib/chat-place.ts) · code · 716 bytes

### conversation.ts

type ObjectValue = Record; const object = (value: unknown): value is ObjectValue => value
!== null && typeof value === "object" && !Array.isArray(value) Notable exports:
`isConversation`.

[`app/src/lib/conversation.ts`](https://github.com/quirq-ai/space-hub/blob/main/app/src/lib/conversation.ts) · code · 548 bytes

### demo-chat.ts

export type DemoMessage = { id: string; role: "user" | "assistant"; content: string; links?:
{ label: string; path: string }[]; }; export type DemoReply = { content: string; links?: {
label: string; path: string }[] }; export type DemoReplies = { type: "demo-replies";
suggestions: { label: string; prompt: string }[]; rules: (DemoReply & { keywords: string[]
Notable exports: `parseDemoReplies`, `sampleReply`, `restoreDemoSession`, `DemoMessage`

[`app/src/lib/demo-chat.ts`](https://github.com/quirq-ai/space-hub/blob/main/app/src/lib/demo-chat.ts) · code · 2722 bytes

### instance-recovery.ts

export const INSTANCE_RECOVERY_API = "/-/api/instance-recovery"; export type
InstanceCoverage = { data: boolean; runtime: boolean; configuration: boolean }; /** A
stopped Docker deployment captured whole, or the hub's own copy of its data made while it
runs.

[`app/src/lib/instance-recovery.ts`](https://github.com/quirq-ai/space-hub/blob/main/app/src/lib/instance-recovery.ts) · code · 6323 bytes

### instants.ts

An Instants library: a project with `instants.json` at its root, written by Instants
(github.com/quirq-ai/instants). Like chat.json makes a folder read as a chat, the manifest
makes the project's Files tab read as a feed of its posts, the way Instants shows them; Code
still shows the files. Notable exports: `isLibrary`, `parsePost`, `slugOf`, `isPostPath`,
`mediaPath`, `latestFirst`, `rediscover`, `topicsOf`, and 10 more.

[`app/src/lib/instants.ts`](https://github.com/quirq-ai/space-hub/blob/main/app/src/lib/instants.ts) · code · 7515 bytes

### jsonl.ts

export type JsonlRecord = { line: number; value: unknown; error?: never } | { line: number;
error: string; raw: string; value?: never } Notable exports: `parseJsonl`, `jsonlPost`,
`JsonlRecord`.

[`app/src/lib/jsonl.ts`](https://github.com/quirq-ai/space-hub/blob/main/app/src/lib/jsonl.ts) · code · 1932 bytes

### markdown.ts

Raw HTML in Markdown, shown as the text it is instead of dropped. Without it, `skipHtml`
turns "Chat/<login>/tasks/" into "Chat//tasks/": the placeholder parses as a tag and
disappears. Nothing is rendered as HTML. Notable exports: `remarkHtmlAsText`.

[`app/src/lib/markdown.ts`](https://github.com/quirq-ai/space-hub/blob/main/app/src/lib/markdown.ts) · code · 903 bytes

### media.ts

Files the browser shows itself: images in an <img>, video in a <video>. Notable exports:
`mediaOf`, `localLink`, `IMAGE`, `VIDEO`.

[`app/src/lib/media.ts`](https://github.com/quirq-ai/space-hub/blob/main/app/src/lib/media.ts) · code · 1040 bytes

### mermaid.ts

A Mermaid diagram file: .mmd or .mermaid, shown as the diagram it draws. Notable exports:
`isMermaid`, `isMermaidFence`.

[`app/src/lib/mermaid.ts`](https://github.com/quirq-ai/space-hub/blob/main/app/src/lib/mermaid.ts) · code · 379 bytes

### onboard.ts

"Onboard with Claude": the prompt that walks Claude Code through adding an agent to the hub
end to end, built from the same commands the Add an agent panel shows, and the link that
opens Claude Code with it filled in. Notable exports: `onboardPrompt`, `OnboardTarget`,
`CLAUDE_CODE_URL`, `serverOf`, `claudeCodeLink`.

[`app/src/lib/onboard.ts`](https://github.com/quirq-ai/space-hub/blob/main/app/src/lib/onboard.ts) · code · 3314 bytes

### path-fold.ts

Which breadcrumb segments fold into the "…" menu so the rest fit in `room`. Where you are
(the last) always stays. Folders fold first, nearest the top first, then the project, then
the space; the menu itself takes `menu`. Any room left over goes back to the folders nearest
where you are. Notable exports: `foldedSegments`.

[`app/src/lib/path-fold.ts`](https://github.com/quirq-ai/space-hub/blob/main/app/src/lib/path-fold.ts) · code · 921 bytes

### rooms.ts

/** Where the explanation of a room's repository is written. */ export const
EXPLAINER_OUTPUT = "Chat/explainer/output/one-pager.md" Notable exports: `repoOfGithubUrl`,
`explainReply`, `stateNow`, `questionsLeft`, `EXPLAINER_OUTPUT`, `ROOM_CHAT_FOLDER`,
`ROOM_CHAT_LOG`, `STATE_TEXT`.

[`app/src/lib/rooms.ts`](https://github.com/quirq-ai/space-hub/blob/main/app/src/lib/rooms.ts) · code · 2599 bytes

### theme.ts

export type ThemePreference = "light" | "dark" | "system"; export const THEME_STORAGE_KEY =
"open-chat:theme:v1"; export const THEME_CHANGE_EVENT = "open-chat:theme-change" Notable
exports: `themePreference`, `ThemePreference`, `THEME_STORAGE_KEY`, `THEME_CHANGE_EVENT`,
`THEME_BOOTSTRAP`.

[`app/src/lib/theme.ts`](https://github.com/quirq-ai/space-hub/blob/main/app/src/lib/theme.ts) · code · 868 bytes

### types.ts

export interface Entry { name: string; /** A slash-separated path relative to the configured
workspace. */ path: string; kind: "directory" | "file"; /** A lowercase file extension
without its leading dot; empty for folders. */ extension: string; size: number; modifiedAt:
string; /** A short line shown instead of "Folder": for spaces and projects, and for fol
Notable exports: `Entry`, `Doc`, `FileView`, `WorkspaceSnapshot`, `PreviewResult`.

[`app/src/lib/types.ts`](https://github.com/quirq-ai/space-hub/blob/main/app/src/lib/types.ts) · code · 1548 bytes

### url-file.ts

Read a plain web URL or a Windows Internet Shortcut without executing its contents. Notable
exports: `parseUrlFile`.

[`app/src/lib/url-file.ts`](https://github.com/quirq-ai/space-hub/blob/main/app/src/lib/url-file.ts) · code · 979 bytes

### workers.ts

Workers launched from a chat, as the app shows them: tasks on the launcher's own runner
(Worker Protocol worker/1), read through the web service (/-/api/workers,
cli/src/workers.ts), and their events folded into messages, steps, links and notes. A launch
is a chat turn that ends with the task's marker.

[`app/src/lib/workers.ts`](https://github.com/quirq-ai/space-hub/blob/main/app/src/lib/workers.ts) · code · 17437 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

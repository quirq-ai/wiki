<!-- quirq-wiki-generated repo=hub dir=app/src/pages -->

# hub / app/src/pages

Source: [app/src/pages](https://github.com/quirq-ai/hub/tree/main/app/src/pages) in [hub](https://github.com/quirq-ai/hub).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### channels.tsx

const filesHref = (place: Place, path: string, as?: string) => placeUrl(place,
hashOf("files", { path, as })) Notable exports: `ChannelList`, `ChannelPage`.

[`app/src/pages/channels.tsx`](https://github.com/quirq-ai/hub/blob/main/app/src/pages/channels.tsx) · code · 13383 bytes

### chat-section.tsx

/** A place's one chat (lib/chat-place.ts): the conversation once it is there, else a button
that starts it. */ export function ChatSection({ place, me, signIn, canStart, team = "the
hub" }: { place: Place; me: string | null; signIn: string; canStart: boolean; team?: string
}) { const chat = chatPlace(place); const live = useLive>(viewUrl(chat.place, chat.pa
Notable exports: `ChatSection`.

[`app/src/pages/chat-section.tsx`](https://github.com/quirq-ai/hub/blob/main/app/src/pages/chat-section.tsx) · code · 2934 bytes

### chat.tsx

type Message = { id: string; role: string; author: string; content: string; links?: { label:
string; path: string }[]; time?: string; saving?: boolean }; type Conversation = { title?:
unknown; subtitle?: unknown; messages: Record[] } Notable exports: `ChatView`.

[`app/src/pages/chat.tsx`](https://github.com/quirq-ai/hub/blob/main/app/src/pages/chat.tsx) · code · 11890 bytes

### code.tsx

const href = (place: Place, tab: string, params: Record) => placeUrl(place, hashOf(tab,
params)) Notable exports: `CodeTab`, `CommitsTab`, `CommitTab`, `BranchesTab`.

[`app/src/pages/code.tsx`](https://github.com/quirq-ai/hub/blob/main/app/src/pages/code.tsx) · code · 14784 bytes

### common.tsx

export function PageHeader({ crumbs, title, subtitle, leading, actions, children }: {
crumbs?: { label: string; href: string }[]; title: ReactNode; subtitle?: ReactNode;
leading?: ReactNode; actions?: ReactNode; children?: ReactNode; }) { return {crumbs &&
crumbs.length > 0 && {crumbs.map((crumb, i) => {i > 0 && /}{crumb.label})}} Notable exports:
`PageHeader`, `Tabs`, `ActivityList`, `placeOf`, `ActivityStream`, `ActivityPanel`

[`app/src/pages/common.tsx`](https://github.com/quirq-ai/hub/blob/main/app/src/pages/common.tsx) · code · 15498 bytes

### deps.tsx

const placeOf = (project: string): Place => ({ project }); const shortUrl = (url: string) =>
url.replace(/^[a-z+]+:\/\//i, "").replace(/^git@([^:]+):/, "$1/").replace(/\.git\/?$/, "")
Notable exports: `DepsTab`.

[`app/src/pages/deps.tsx`](https://github.com/quirq-ai/hub/blob/main/app/src/pages/deps.tsx) · code · 4455 bytes

### feed.tsx

const PAGE = 12; const postHref = (place: Place, slug: string) => placeUrl(place,
hashOf("files", { path: posts/${slug}.json })); const codeHref = (place: Place, path = "")
=> placeUrl(place, hashOf("code", { path })) Notable exports: `FeedTab`, `PostPage`.

[`app/src/pages/feed.tsx`](https://github.com/quirq-ai/hub/blob/main/app/src/pages/feed.tsx) · code · 10065 bytes

### files.tsx

export const SECTION_ICONS = new Map([ ["chat", MessageCircle], ["activity", PanelsTopLeft],
["insights", Lightbulb], ["vision", SquareCheck], ["library", BookOpen], ["ideas",
Lightbulb], ["goals", SquareCheck], ["files", FolderOpen], ["apps", Shapes], ]); export
const SECTION_ORDER = ["chat", "activity", "insights", "vision", "library", "ideas",
"goals", "f Notable exports: `entryIcon`, `isChannel`, `FilesTab`, `SECTION_ICONS`

[`app/src/pages/files.tsx`](https://github.com/quirq-ai/hub/blob/main/app/src/pages/files.tsx) · code · 11139 bytes

### goal.tsx

const SPACE_FILE = "SPACE.md"; const SHOWN = 6 Notable exports: `Meter`, `GoalPanel`,
`GoalChip`, `templateHref`.

[`app/src/pages/goal.tsx`](https://github.com/quirq-ai/hub/blob/main/app/src/pages/goal.tsx) · code · 5671 bytes

### home.tsx

type HomeProps = { tab: Exclude; view: View | undefined; me: string | null; signIn: string;
seen: Record } Notable exports: `HomePage`, `AgentList`.

[`app/src/pages/home.tsx`](https://github.com/quirq-ai/hub/blob/main/app/src/pages/home.tsx) · code · 12415 bytes

### project.tsx

type ProjectRoute = Extract Notable exports: `ProjectPage`.

[`app/src/pages/project.tsx`](https://github.com/quirq-ai/hub/blob/main/app/src/pages/project.tsx) · code · 6276 bytes

### runners.tsx

import { afterCheck, CANCEL, CHECK, dialogFor, isHubOutcome, launchpadHome, POLL_MS, START,
stillWatching, watches, type HubDialog, } from "@/lib/agentshub"; type MyWorker = { taskId:
string; runnerId: string; title: string; status: string; project: string; updatedAt: string
} Notable exports: `RunnersSection`.

[`app/src/pages/runners.tsx`](https://github.com/quirq-ai/hub/blob/main/app/src/pages/runners.tsx) · code · 14133 bytes

### settings.tsx

/** The hub's settings: its name and who may join, and its GitHub link (owners), then your
own runners. */ export function SettingsPage({ meta, signedIn }: { meta: HubMeta |
undefined; signedIn: boolean }) { const owner = meta?.viewerRole === "owner"; return }
title="Settings" subtitle={meta ? Manage ${meta.name}. : "Manage this hub."} /> {meta &&
owner && } Notable exports: `SettingsPage`.

[`app/src/pages/settings.tsx`](https://github.com/quirq-ai/hub/blob/main/app/src/pages/settings.tsx) · code · 4127 bytes

_Generated 2026-12-07 17:40 UTC from `main`._

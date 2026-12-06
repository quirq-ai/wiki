<!-- quirq-wiki-generated repo=hub dir=app/src -->

# hub / app/src

Source: [app/src](https://github.com/quirq-ai/hub/tree/main/app/src) in [hub](https://github.com/quirq-ai/hub).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### api.ts

/** Where the page is: the hub (no project), or a project. */ export type Place = { project:
string } Notable exports: `viewUrl`, `codeUrl`, `activityUrl`, `fetchActivity`, `placeUrl`,
`whoHref`, `avatarUrl`, `startChat`, and 37 more.

[`app/src/api.ts`](https://github.com/quirq-ai/hub/blob/main/app/src/api.ts) · code · 12853 bytes

### app.css

The hub's app. Its palette and frame (sidebar, inset header) are in shell.css. Leading class
selectors include `quiet`, `small`, `strong`, `main-scroll`, `page`, `inspector`,
`inspector-head`, `inspector-note`, and 286 more. Defines or consumes CSS custom properties
(design tokens).

[`app/src/app.css`](https://github.com/quirq-ai/hub/blob/main/app/src/app.css) · code · 69778 bytes

### app.tsx

const HUB: Place = { project: "" }; const SEEN = "hub:seen:v1"; const RAIL = "hub:rail:v1";
const ACTIVITY = "hub:activity:v1"; const TAB_TITLES: Record = { team: "Team", agents:
"Agents", chat: "Chat", activity: "Activity", settings: "Settings" } Notable exports: `App`.

[`app/src/app.tsx`](https://github.com/quirq-ai/hub/blob/main/app/src/app.tsx) · code · 12413 bytes

### content.css

Stylesheet `content.css` for layout and visual treatment in this folder. Leading class
selectors include `app-shell`, `app-header`, `brand`, `brand-name`, `quirqy-avatar`, `round-
button`, `header-left`, `header-right`, and 105 more. Defines or consumes CSS custom
properties (design tokens).

[`app/src/content.css`](https://github.com/quirq-ai/hub/blob/main/app/src/content.css) · code · 30701 bytes

### feed.css

An Instants library's feed and post pages (pages/feed.tsx) and slides
(components/slides.tsx). Leading class selectors include `instants`, `feed-head`, `feed-
bar`, `feed-order`, `feed-search`, `instants-kind`, `feed-topics`, `feed-list`, and 54 more.
Defines or consumes CSS custom properties (design tokens).

[`app/src/feed.css`](https://github.com/quirq-ai/hub/blob/main/app/src/feed.css) · code · 14573 bytes

### main.tsx

The hub's app: a desktop-style interface for every space and project on the hub.

[`app/src/main.tsx`](https://github.com/quirq-ai/hub/blob/main/app/src/main.tsx) · code · 429 bytes

### router.ts

/** * The app owns two kinds of path (/ and /); everything inside the * hub or a project
lives in the hash, as "/?", so the server and * its proxy only ever see those paths.

[`app/src/router.ts`](https://github.com/quirq-ai/hub/blob/main/app/src/router.ts) · code · 4179 bytes

### shell.css

The frame every page of the hub shares, after shadcn's sidebar-07: the Leading class
selectors include `shell`, `progress`, `inset-header`, `side-trigger`, `inset-sep`, `inset-
crumbs`, `path-ruler`, `toolbar-spacer`, and 64 more. Defines or consumes CSS custom
properties (design tokens).

[`app/src/shell.css`](https://github.com/quirq-ai/hub/blob/main/app/src/shell.css) · code · 25465 bytes

_Generated 2026-12-06 14:46 UTC from `main`._

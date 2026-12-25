<!-- quirq-wiki-generated repo=chat dir=src/components -->

# chat / src/components

Source: [src/components](https://github.com/quirq-ai/chat/tree/main/src/components) in [chat](https://github.com/quirq-ai/chat).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### ChatApp.tsx

import { AlertIcon, ArrowDownIcon, ChevronDownIcon, CloseIcon, DeleteIcon, EditIcon,
InstallIcon, LightbulbIcon, MicIcon, MenuIcon, MoreIcon, NewChatIcon, PlugIcon, RetryIcon,
SendIcon, SidebarIcon, QuirqIcon, QuirqMark, QuirqWordmark, StopIcon, ToolIcon, } from
"./Icons"; type UiStatus = MessageRow["status"] | "streaming"; /** asking: waiting for the
person Notable exports: `ChatApp`. Marked `'use client'` so it runs in the browser.

[`src/components/ChatApp.tsx`](https://github.com/quirq-ai/chat/blob/main/src/components/ChatApp.tsx) · code · 39058 bytes

### Connectors.tsx

Connectors: the MCP servers a user added, in a panel to add, sign in to, switch on and off,
and set what each tool may do; and a small menu in the composer to switch them on and off.
Notable exports: `ConnectorsPanel`, `ConnectorsMenu`. Marked `'use client'` so it runs in
the browser.

[`src/components/Connectors.tsx`](https://github.com/quirq-ai/chat/blob/main/src/components/Connectors.tsx) · code · 16761 bytes

### Icons.tsx

Icons from xo-coworker's icon pack (core/ui/icons/source/xo), drawn in the current text
colour. Notable exports: `MoreIcon`, `StopIcon`, `QuirqMark`, `QuirqIcon`, `QuirqWordmark`,
`SidebarIcon`, `NewChatIcon`, `EditIcon`, and 17 more.

[`src/components/Icons.tsx`](https://github.com/quirq-ai/chat/blob/main/src/components/Icons.tsx) · code · 8085 bytes

### Main.tsx

/** The whole app for one URL: the sign-in page, or the chat with id open (null: a new
chat). */ export async function Main({ id }: { id: string | null }) { await connection(); //
always at request time: settings come from the running server's environment if
(!configured()) return ; const { userId } = await auth(); if (!userId) return Notable
exports: `Main`. Wired into a Next.js app (App Router or Next APIs).

[`src/components/Main.tsx`](https://github.com/quirq-ai/chat/blob/main/src/components/Main.tsx) · code · 2694 bytes

### Markdown.tsx

The model's answer as Markdown (GitHub flavour). Raw HTML in the answer is shown as text,
never run. Notable exports: `CopyButton`, `Markdown`. Marked `'use client'` so it runs in
the browser.

[`src/components/Markdown.tsx`](https://github.com/quirq-ai/chat/blob/main/src/components/Markdown.tsx) · code · 2412 bytes

### Pwa.tsx

/** Registers /sw.js (public/sw.js), in production builds only, so the app can be installed.

[`src/components/Pwa.tsx`](https://github.com/quirq-ai/chat/blob/main/src/components/Pwa.tsx) · code · 4384 bytes

### Usage.tsx

What the user has used and has left at the inference gateway: a meter in the sidebar,
details in a panel. Notable exports: `UsageCard`, `UsagePanel`. Marked `'use client'` so it
runs in the browser.

[`src/components/Usage.tsx`](https://github.com/quirq-ai/chat/blob/main/src/components/Usage.tsx) · code · 6280 bytes

### Voice.tsx

Voice mode: talk with the model out loud. The microphone streams to the gateway's realtime
API (straight from the browser, with a one-minute single-use secret from
/api/voice/session). The server decides when you have finished talking, answers with Qwen4
and speaks the answer back sentence by sentence. Talk over it to interrupt. Each exchange is
saved in the chat as text. Notable exports: `VoiceMode`, `SavedTurn`.

[`src/components/Voice.tsx`](https://github.com/quirq-ai/chat/blob/main/src/components/Voice.tsx) · code · 11770 bytes

_Generated 2026-12-25 12:43 UTC from `main`._

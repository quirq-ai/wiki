<!-- quirq-wiki-generated repo=chat dir=src/app -->

# chat / src/app

Source: [src/app](https://github.com/quirq-ai/chat/tree/main/src/app) in [chat](https://github.com/quirq-ai/chat).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### globals.css

quirq chat: xo-coworker's dark theme (core/ui/tokens.css), cut down to what a chat needs.
Leading class selectors include `icon-btn`, `app`, `app--folded`, `scrim`, `side`, `side-
top`, `brand`, `brand-name`, and 166 more. Defines or consumes CSS custom properties (design
tokens).

[`src/app/globals.css`](https://github.com/quirq-ai/chat/blob/main/src/app/globals.css) · code · 36841 bytes

### layout.tsx

export const metadata: Metadata = { title: "quirq chat", description: "Chat with the open
models on quirq inference.", applicationName: "quirq chat", icons: { icon: "/favicon.svg",
apple: "/apple-touch-icon.png" }, Installed on an iPhone or iPad: its name under the icon,
and a black status bar over the dark app. appleWebApp: { capable: true, title: "quirq"
Notable exports: `RootLayout`, `metadata`, `viewport`.

[`src/app/layout.tsx`](https://github.com/quirq-ai/chat/blob/main/src/app/layout.tsx) · code · 1663 bytes

### manifest.ts

The web app manifest (served at /manifest.webmanifest): what a phone or desktop needs to
install quirq chat as an app of its own, with its name, icons and colours, opening in its
own window. Notable exports: `manifest`.

[`src/app/manifest.ts`](https://github.com/quirq-ai/chat/blob/main/src/app/manifest.ts) · code · 1161 bytes

### page.tsx

export default function Home() { return ; } Notable exports: `Home`.

[`src/app/page.tsx`](https://github.com/quirq-ai/chat/blob/main/src/app/page.tsx) · code · 107 bytes

_Generated 2026-12-23 12:46 UTC from `main`._

<!-- quirq-wiki-generated repo=xo-landing dir=app -->

# xo-landing / app

Source: [app](https://github.com/quirq-ai/xo-landing/tree/main/app) in [xo-landing](https://github.com/quirq-ai/xo-landing).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### favicon.ico

Binary ICO asset (14.7 KB). Left unsummarized; open the file in the source repository if you
need the actual bytes. Wiki pages do not copy images, fonts, archives, or other generated
blobs.

[`app/favicon.ico`](https://github.com/quirq-ai/xo-landing/blob/main/app/favicon.ico) · binary · 15086 bytes

### globals.css

Stylesheet `globals.css` for layout and visual treatment in this folder. Defines or consumes
CSS custom properties (design tokens).

[`app/globals.css`](https://github.com/quirq-ai/xo-landing/blob/main/app/globals.css) · code · 6465 bytes

### layout.tsx

import React from "react" import type { Metadata } from 'next' import { Instrument_Sans,
Instrument_Serif, JetBrains_Mono } from 'next/font/google' import { Analytics } from
'@vercel/analytics/next' import { PostHogProvider } from '@/lib/posthog-provider' import {
Toaster } from '@/components/ui/sonner' import './globals.css' Notable exports:
`RootLayout`, `metadata`. Wired into a Next.js app (App Router or Next APIs).

[`app/layout.tsx`](https://github.com/quirq-ai/xo-landing/blob/main/app/layout.tsx) · code · 1437 bytes

### page.tsx

export default function Home() { return ( Notable exports: `Home`.

[`app/page.tsx`](https://github.com/quirq-ai/xo-landing/blob/main/app/page.tsx) · code · 1187 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

<!-- quirq-wiki-generated repo=xo-landing dir=components/blog -->

# xo-landing / components/blog

Source: [components/blog](https://github.com/quirq-ai/xo-landing/tree/main/components/blog) in [xo-landing](https://github.com/quirq-ai/xo-landing).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### journey-explorer.tsx

function Highlighted({ title, highlight }: { title: string; highlight?: string }) { if
(!highlight || !title.includes(highlight)) return <>{title}; const [before, after] =
title.split(highlight); return ( {before} {highlight} {after} Notable exports:
`JourneyExplorer`. Marked `'use client'` so it runs in the browser.

[`components/blog/journey-explorer.tsx`](https://github.com/quirq-ai/xo-landing/blob/main/components/blog/journey-explorer.tsx) · code · 7845 bytes

### journey-page.tsx

/* Shared shell for every XO × Partner journey page. Notable exports: `JourneyPage`.

[`components/blog/journey-page.tsx`](https://github.com/quirq-ai/xo-landing/blob/main/components/blog/journey-page.tsx) · code · 7943 bytes

### partner-lockup.tsx

Generalized XO × Partner lockup: logos only, no wordmark text. Notable exports:
`PartnerLockup`.

[`components/blog/partner-lockup.tsx`](https://github.com/quirq-ai/xo-landing/blob/main/components/blog/partner-lockup.tsx) · code · 2647 bytes

### work-results.tsx

/* Search-results treatment for a partner journey: every piece of work rendered like a
result, expanding inline to the full chapter. */ Notable exports: `WorkResults`. Marked
`'use client'` so it runs in the browser.

[`components/blog/work-results.tsx`](https://github.com/quirq-ai/xo-landing/blob/main/components/blog/work-results.tsx) · code · 7190 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

<!-- quirq-wiki-generated repo=xo-landing dir=components/landing -->

# xo-landing / components/landing

Source: [components/landing](https://github.com/quirq-ai/xo-landing/tree/main/components/landing) in [xo-landing](https://github.com/quirq-ai/xo-landing).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### ai-view-button.tsx

/* A quiet nav button that opens the whitepaper's AI view. Styled like the Docs pill so it
stays subtle: soft moonlight white on a thin outline, no icon. */ Notable exports:
`AiViewButton`. Wired into a Next.js app (App Router or Next APIs). Marked `'use client'` so
it runs in the browser.

[`components/landing/ai-view-button.tsx`](https://github.com/quirq-ai/xo-landing/blob/main/components/landing/ai-view-button.tsx) · code · 955 bytes

### ascii-scene.tsx

interface Point3D { x: number; y: number; z: number; } Notable exports: `AsciiScene`. Marked
`'use client'` so it runs in the browser.

[`components/landing/ascii-scene.tsx`](https://github.com/quirq-ai/xo-landing/blob/main/components/landing/ascii-scene.tsx) · code · 6149 bytes

### cta-section.tsx

const faqs: { question: string; answer: React.ReactNode }[] = [ { question: "What exactly is
an environment?", answer: "A workspace where your agent does real work: runtime, memory,
tools, and a record of everything that happens. A desk, not a chat window. (Environment and
workspace mean the same thing; pricing is per workspace.)", }, { question: "What is a
Notable exports: `CtaSection`. Marked `'use client'` so it runs in the browser.

[`components/landing/cta-section.tsx`](https://github.com/quirq-ai/xo-landing/blob/main/components/landing/cta-section.tsx) · code · 7926 bytes

### developers-section.tsx

export function DevelopersSection() { const [isVisible, setIsVisible] = useState(false);
const sectionRef = useRef(null) Notable exports: `DevelopersSection`. Marked `'use client'`
so it runs in the browser.

[`components/landing/developers-section.tsx`](https://github.com/quirq-ai/xo-landing/blob/main/components/landing/developers-section.tsx) · code · 3432 bytes

### dna-visualization.tsx

Rotating 3D double-helix (DNA) visualization Notable exports: `DnaVisualization`. Marked
`'use client'` so it runs in the browser.

[`components/landing/dna-visualization.tsx`](https://github.com/quirq-ai/xo-landing/blob/main/components/landing/dna-visualization.tsx) · code · 3974 bytes

### environment-diagram.tsx

/* Intent in, outcome out. The environment is what turns a business intent into a verified,
priced outcome: not prompts, not sessions, not API calls. Cycles through real examples so
the unit of work is concrete, not abstract. */ Notable exports: `EnvironmentDiagram`. Marked
`'use client'` so it runs in the browser.

[`components/landing/environment-diagram.tsx`](https://github.com/quirq-ai/xo-landing/blob/main/components/landing/environment-diagram.tsx) · code · 9531 bytes

### features-section.tsx

const features: { number: string; title: string; description: string; stats?: { value:
string; label: string }; }[] = [ { number: "01", title: "A definition of done", description:
"You say what finished and correct looks like before the agent starts.", }, { number: "02",
title: "A checkable result", description: "The environment snapshots state before and af
Notable exports: `FeaturesSection`. Marked `'use client'` so it runs in the browser.

[`components/landing/features-section.tsx`](https://github.com/quirq-ai/xo-landing/blob/main/components/landing/features-section.tsx) · code · 9649 bytes

### footer-section.tsx

const productLinks = [ { name: "Why XO", href: "/#features" }, { name: "How it works", href:
"/#how-it-works" }, { name: "Pricing", href: "/#pricing" }, ] Notable exports:
`FooterSection`. Marked `'use client'` so it runs in the browser.

[`components/landing/footer-section.tsx`](https://github.com/quirq-ai/xo-landing/blob/main/components/landing/footer-section.tsx) · code · 4811 bytes

### hero-section.tsx

const cyclingWords = [ "AI agents.", "teammates.", "partners.", "coworkers.", ] Notable
exports: `HeroSection`. Marked `'use client'` so it runs in the browser.

[`components/landing/hero-section.tsx`](https://github.com/quirq-ai/xo-landing/blob/main/components/landing/hero-section.tsx) · code · 9080 bytes

### how-it-works-section.tsx

const steps = [ { number: "01", title: "Create", subtitle: "a project", description: "Pick a
template: Cowork, OpenClaw, Hermes, or Claude Code. Full terminal access included.", }, {
number: "02", title: "Set up", subtitle: "the essentials", description: "Connect a model,
sync your data, add secrets. That's the whole checklist between created and ready.", }
Notable exports: `HowItWorksSection`. Marked `'use client'` so it runs in the browser.

[`components/landing/how-it-works-section.tsx`](https://github.com/quirq-ai/xo-landing/blob/main/components/landing/how-it-works-section.tsx) · code · 7664 bytes

### impact-calculator.tsx

/* The tenure curve, made computable: the same cost-per-run chart, dollar-scaled by two
dials (AI spend, units of work) and scrubbable by pointer. Without an environment the cost
per run stays flat; inside one it settles 42% lower by run 50. */ Notable exports:
`ImpactCalculator`. Wired into a Next.js app (App Router or Next APIs). Marked `'use
client'` so it runs in the browser.

[`components/landing/impact-calculator.tsx`](https://github.com/quirq-ai/xo-landing/blob/main/components/landing/impact-calculator.tsx) · code · 6092 bytes

### integrations-section.tsx

const logos: Record = { Claude: ( Notable exports: `IntegrationsSection`. Marked `'use
client'` so it runs in the browser.

[`components/landing/integrations-section.tsx`](https://github.com/quirq-ai/xo-landing/blob/main/components/landing/integrations-section.tsx) · code · 17503 bytes

### metrics-section.tsx

function GridBackground() { const canvasRef = useRef(null); const timeRef = useRef(0); const
frameRef = useRef(0) Notable exports: `MetricsSection`. Marked `'use client'` so it runs in
the browser.

[`components/landing/metrics-section.tsx`](https://github.com/quirq-ai/xo-landing/blob/main/components/landing/metrics-section.tsx) · code · 7984 bytes

### navigation.tsx

const navLinks = [ { name: "How it works", href: "/#how-it-works" }, { name: "Why XO", href:
"/#features" }, { name: "Pricing", href: "/#pricing" }, { name: "Whitepaper", href:
"/whitepaper" }, ] Notable exports: `Navigation`. Marked `'use client'` so it runs in the
browser.

[`components/landing/navigation.tsx`](https://github.com/quirq-ai/xo-landing/blob/main/components/landing/navigation.tsx) · code · 6835 bytes

### pricing-section.tsx

const plans = [ { name: "Free", description: "Start at zero, upgrade when the work sticks.",
price: { monthly: 0 }, trial: "Free forever", features: [ "1 workspace to start", "10
workspaces free for researchers", "Full SDK + usage dashboards", ], cta: "Sign up",
highlight: false, }, { name: "Starter", description: "10 workspaces to put agents to work.",
pric Notable exports: `PricingSection`. Marked `'use client'` so it runs in the browser.

[`components/landing/pricing-section.tsx`](https://github.com/quirq-ai/xo-landing/blob/main/components/landing/pricing-section.tsx) · code · 11418 bytes

### security-section.tsx

const securityFeatures = [ { icon: Shield, title: "Environment isolation", description:
"Each agent runs in its own sandboxed environment.", image: "/images/isolated.jpg", }, {
icon: Lock, title: "Encrypted memory", description: "Data encrypted at rest and in
transit.", image: "/images/encrypted.jpg", }, { icon: Eye, title: "Full audit trails",
description Notable exports: `SecuritySection`.

[`components/landing/security-section.tsx`](https://github.com/quirq-ai/xo-landing/blob/main/components/landing/security-section.tsx) · code · 7753 bytes

### testimonials-section.tsx

const testimonials = [ { quote: "We shipped a full Linear triage agent. It closes tickets.
We pay when tickets close.", author: "Rahul Mehta", role: "CTO", company: "Crestline AI",
metric: { value: "73%", label: "Lower cost per ticket" }, }, { quote: "The workspace runs
the same in our Coder setup and on my laptop. One image, no drift.", author: "Tanya Osei"
Notable exports: `TestimonialsSection`. Marked `'use client'` so it runs in the browser.

[`components/landing/testimonials-section.tsx`](https://github.com/quirq-ai/xo-landing/blob/main/components/landing/testimonials-section.tsx) · code · 8422 bytes

### trusted-by-section.tsx

type Partner = { name: string; src?: string; sizeClass?: string; } Notable exports:
`TrustedBySection`. Marked `'use client'` so it runs in the browser.

[`components/landing/trusted-by-section.tsx`](https://github.com/quirq-ai/xo-landing/blob/main/components/landing/trusted-by-section.tsx) · code · 2574 bytes

### whitepaper-section.tsx

import { WHITEPAPER_PDF_DOWNLOAD_PATH, } from "@/lib/whitepaper-pdf" Notable exports:
`WhitepaperSection`. Marked `'use client'` so it runs in the browser.

[`components/landing/whitepaper-section.tsx`](https://github.com/quirq-ai/xo-landing/blob/main/components/landing/whitepaper-section.tsx) · code · 4705 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

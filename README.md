> Self-hosted news + membership platform for independent publishers.

OpenNews is an open-source news platform built to escape WordPress lock-in for small and medium newsrooms. Donation-supported, member-gated, and operable at high traffic on commodity infrastructure. Built for publishers who need editorial control, ownership of their reader data, and a stack they can actually run.

```text
// STATUS
Pre-1.0 · in active development · not yet production-recommended
```

```text
// STACK
Next.js 15 (App Router) · Payload CMS · Stripe · Postgres · TypeScript
```

```text
// WHY
WordPress is the default for independent newsrooms because the alternatives
require a team. OpenNews is the alternative for publishers who want:

  →  ownership of subscriber and donor data
  →  editorial workflows that match their newsroom
  →  no per-seat CMS pricing as the team grows
  →  a deployable stack rather than a SaaS dependency
```

```text
// FEATURES
Editorial    →  drafts, scheduled publishing, multi-author bylines
Membership   →  Stripe-backed subscriptions, member-only content gating
Donations    →  one-time and recurring, donor management
Performance  →  static + ISR rendering for high-traffic pages
Operations   →  self-hosted, container-friendly, no vendor SDKs at runtime
```

```text
// QUICK START
git clone https://github.com/rudolphh/opennews.git
cd opennews
cp .env.example .env       # configure DB, Stripe, Payload secret
npm install
npm run dev
```

```text
// ROADMAP
v0.x  →  core editorial + membership flows
v1.0  →  production deployment guide, migration tooling from WordPress
v1.x  →  multi-publication support, ad-free monetization primitives
```

```text
// LICENSE
MIT
```

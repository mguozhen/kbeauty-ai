---
name: Phase 1 — KBeauty Coach iOS App
description: Single-feature AI app — photo + goal → 1-2 surgery recommendations + Korean doctor direction. Demand-side validation only; no booking, no contracts, no clinic relationships yet.
slug: phase1-ai-coach
owner: kbeauty-ceo
---

# Phase 1 — KBeauty Coach

The minimum viable AI Agent product. One iOS app that gives plastic surgery recommendations from a face photo + goal. **No marketplace, no contracts, no cross-border ops.** Just demand-side validation through a viral consumer app.

## Why this is M1, not the marketplace

Original M1 was a 4-agent dual-sided marketplace. That had three structural problems:
1. **Supply-side dead start**: Korean clinics won't sign without proven CN demand
2. **Medical liability**: any booking flow takes on real legal exposure
3. **Heavy build**: cdc-bridge + 4 agents + bilingual contracts = 4-6 weeks before first user value

Phase 1 inverts this. Build a consumer app that:
- Generates demand-side data we can later sell to clinics
- Has near-zero medical liability (recommendations only, with explicit "not medical advice" framing)
- Ships in 4-6 weeks with one iOS dev + one designer
- Becomes its own GTM engine via UGC sharing (every result is a Xiaohongshu card)

After Phase 1 hits triggers (30K+ monthly evaluations, 200+ high-intent leads/month), we have leverage to start Phase 2 (content) and Phase 3 (the marketplace).

## What ships

- iOS app (SwiftUI, iOS 17+) — see [`docs/app-coach-spec.md`](../../docs/app-coach-spec.md) for full spec
- Procedure knowledge base in `~/kbeauty-shared/procedures.json` (12 most-common procedures)
- `face-procedure-match` skill **fully implemented** (the only skill from old M1 that survives Phase 1)
- TestFlight beta (50 friends-and-family) → App Store launch (US/JP storefronts first, CN later)
- Founder's personal Xiaohongshu/Douyin content as launch channel

## What is explicitly NOT in Phase 1

- ❌ All other agents (`consultant-cn`, `clinic-ops-kr`, `booking-ops`, `kbeauty-ceo`) — they exist as specs in `agents/` but are not deployed
- ❌ Korean clinic onboarding
- ❌ Bilingual contracts
- ❌ cdc-bridge (no Paperclip yet)
- ❌ Web app, Android, Mini Program
- ❌ Any payment to clinics or commission structure

## Done definition

Phase 1 is done when **all** are true:
1. App is live on App Store with ≥4.5 stars (first 100 reviews)
2. ≥30,000 evaluations completed in a month
3. ≥200 high-intent leads / month captured (the "我想认真做" CTA)
4. Founder has manually completed ≥30 surgery referrals via personal WeChat / 1:1
5. Premium subscription revenue ≥ ¥30,000 / month

Hitting all 5 unlocks Phase 2 (content factory) and Phase 3 (marketplace).

## Hard budget

- iOS dev (contractor or solo founder): 4-6 weeks
- Designer: 1 week (already done — KBeauty.ai design language exists in `~/kbeauty-web/`)
- Claude API costs (AI inference): ~¥0.3 per evaluation × 30K/mo = ~¥9,000/mo (covered by ~¥30K subscription target)
- TelemetryDeck + Crashlytics: ¥0 (free tiers)
- App Store dev account: ¥99 USD/yr
- Founder's marketing time: 2-3h/day shooting Xiaohongshu/Douyin during launch

Total Phase 1 cash burn outside founder time: < ¥15K (pre-launch) + ¥10K/mo (operating).

## Repo location

iOS app code: `~/kbeauty-coach/` (separate sibling repo to be scaffolded)

Why separate from `~/kbeauty.ai/`: agentcompanies/v1 spec is for agent packages, not Swift code. The app is also versioned/deployed independently from the company strategy.

## Open questions for founder

These are not blockers for scaffolding — they're for the founder to think about before W3:

1. **Who's writing Swift?** Solo founder, contractor, or small Shanghai dev team?
2. **App store strategy**: launch US first (no CN medical regulation) and back-port to CN, or skip CN entirely?
3. **Content launch fallback**: if Xiaohongshu doesn't ignite organically, are you willing to put ¥50K against the first 90 days of paid + influencer seeding?

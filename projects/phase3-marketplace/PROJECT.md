---
name: Phase 3 — Marketplace + Cross-Border Ops
description: The full agent-native marketplace. Triggers when Phase 1 (App) + Phase 2 (Content) have produced 5K+ qualified leads and 30+ manual referrals. This is when we start signing Korean clinics and bring up the agent roster.
slug: phase3-marketplace
owner: kbeauty-ceo
---

# Phase 3 — Marketplace

The original "M1" plan from 2026-05-04, repositioned to where it belongs: **after** demand-side validation, not before.

## Trigger to start

All of these must be true:
- Phase 1 App: ≥30 manually-completed surgery referrals via founder's personal WeChat
- Phase 1 App: ≥5,000 high-intent leads with full intake data
- Phase 2 Content: top-3 SEO keywords pulling >5K/mo organic search
- ≥3 top-tier 강남/압구정/청담 clinics have proactively reached out to the founder asking for partnership terms

Until **clinics chase us**, we're just another middleman trying to sell them lower commission. That's a losing pitch. Wait for the inversion.

## What ships (the original "M1" plan, intact)

- 4 agents: `consultant-cn`, `clinic-ops-kr`, `booking-ops`, `kbeauty-ceo`
- 3 custom skills: `kr-clinic-verify`, `contract-cn-kr` (face-procedure-match already done in Phase 1)
- `cdc-bridge` adapter for WeChat ↔ Paperclip (see `docs/cdc-bridge-spec.md`)
- 5 partner clinics signed via direct deals (no exclusivity)
- Bilingual contracts with doctor-lock + 200% swap penalty
- 90-day post-op follow-up loop (manual at first, `recovery-90d` agent in Phase 4)

## Why this works in Phase 3 but failed as M1

| Dimension | If we did this as M1 | Doing it as Phase 3 |
|---|---|---|
| Clinic negotiating power | Zero — we're an unknown brand | High — we walk in with 5K qualified leads + ≥30 completed referrals |
| Medical liability | Heavy (we're booking surgeries) | Manageable (App's 6 months of "AI is not medical advice" framing has set expectations) |
| Build complexity | 4 agents + cdc-bridge + contracts in 4-6 weeks | Months of prep, can take 12 weeks |
| Cash burn before revenue | High (¥106K / mo human nodes from day 1) | Funded by Phase 1 subscription revenue (~¥30-50K MRR by trigger time) |
| GTM motion | Cold pitching clinics on commission | Showing clinics user data spreadsheets ("here are 50 people who want 鼻综合 in your district this quarter") |

## What's deferred until Phase 4

- `growth` agent (Phase 2 ran the content engine semi-manually; Phase 4 fully automates)
- `finance-ops` agent (manual reconciliation in Phase 3)
- `trust-safety` agent (founder + lawyer review in Phase 3)
- `recovery-90d` agent (manual CS person in Phase 3)

Original 8-agent design from the plan file remains the **end state**. Phase 3 ships only the 4 highest-leverage ones.

## Done definition

- 30+ surgeries booked / month
- Single-clinic concentration ≤20% of monthly volume (multi-clinic redundancy)
- ¥6M annual revenue run rate
- Zero serious medical incidents
- ¥500K Make-It-Right pool intact (or, if used, replenished within 30 days)

## Hard budget (when Phase 3 starts)

- Korean physician retainer: ¥56K / month
- Seoul ops liaison: ¥35K / month
- 24h CN customer success: ¥15K / month
- Third-party malpractice insurance: ¥30K / year
- ¥500K Make-It-Right pool: held in escrow

Total: ~¥106K monthly + ¥530K reserve. Funded by Phase 1+2 revenue accumulation.

## Reference

Full original architecture, agent specs, handoffs, and verification scripts:
- `~/kbeauty.ai/agents/*` (all 4 AGENTS.md files)
- `~/kbeauty.ai/skills/{kr-clinic-verify,contract-cn-kr,face-procedure-match}/SKILL.md`
- `~/kbeauty.ai/docs/cdc-bridge-spec.md`
- `~/kbeauty.ai/docs/positioning-vs-beautsgo.md`
- `~/.claude/plans/agent-kbeauty-ai-dynamic-pine.md` (the original plan; treat as historical context — not active)

---
name: KBeauty.ai
description: Direct-connect platform between Chinese users and Korean cosmetic surgery clinics — replacing 30-40% middleman markup with AI-native operations, transparent pricing, and 90-day post-op follow-up.
slug: kbeauty-ai
schema: agentcompanies/v1
version: 0.1.0
license: MIT
authors:
  - name: hunter
goals:
  - Replace traditional Chinese-to-Korean medical tourism middlemen with AI-native operations
  - Deliver original-clinic pricing + transparent dual-language contracts to Chinese users
  - Give Korean clinics direct Chinese traffic without losing 30-40% to agencies
  - Year 1 target: 1,000 surgeries booked, ¥6M gross profit, zero medical incidents
tags:
  - medical-tourism
  - cross-border
  - korean-aesthetics
  - marketplace
  - cn-kr
---

# KBeauty.ai

KBeauty.ai is an agent-native marketplace that runs end-to-end between Chinese users seeking Korean cosmetic surgery and Seoul's 강남/압구정/청담 clinics — without middlemen.

## What We Do

- **For Chinese users**: book Korean surgery at original-clinic pricing with transparent dual-language contracts, AI-driven doctor matching, medical-grade translation, and 90-day post-op follow-up by the operating surgeon.
- **For Korean clinics**: direct Chinese patient flow with no agency commission, automated bilingual content marketing, and a Chinese-language CRM/EMR layer included.

## Who We Are

Hub-and-spoke organization. The CEO sets weekly direction and routes escalations. Four specialist agents cover the M1 user journey: a Chinese-language consultant, a Korean clinic-side operator, and a travel/booking specialist. Three human roles are non-negotiable: a licensed Korean attending physician (signs all medical recommendations), a Seoul ops liaison (in-person crisis response), and a 24h Chinese customer success owner (visible-human trust anchor).

The full target organization grows to 8 agents (adding growth, finance-ops, trust-safety, recovery-90d) once M1 closes 30 surgeries/month.

## How Work Flows

```
Xiaohongshu / Douyin content (growth, M2+)
    └→ WeChat inbound → consultant-cn (chat + photo intake)
        └→ Korean physician sign-off (human, 24h)
        └→ Video consultation with KR doctor
        └→ User signs contract directly with clinic (KBeauty.ai as 见证人)
        └→ Deposit paid → booking-ops takes over
            └→ Visa + flight + hotel + airport pickup
            └→ Surgery day in Seoul
            └→ recovery-90d (M2+) handles D1-D90 follow-up
```

`clinic-ops-kr` runs in parallel as the supply-side feeder: onboarding, credential verification against 보건복지부 (Korean Ministry of Health & Welfare), contract templates, slot inventory.

## Critical Constraints

- **Medical liability**: KBeauty.ai never holds medical credentials. All medical decisions are made by licensed Korean attending physicians; AI outputs are always labeled "참고용 / 参考性" until a human physician signs off.
- **Compliance posture**: Information service platform under CN 《医疗广告管理办法》, witness party (见证人) under KR 의료법. Never advertise specific procedures or clinics in regulated channels.
- **Multi-clinic redundancy**: No single clinic >20% of monthly volume — protects against competitor exclusivity lock-ins (美呗/新氧).
- **Pre-funded crisis pool**: ¥500K "Make It Right" fund + ¥2M/case third-party malpractice insurance line item from day one.

## Reading Order for New Agents

1. This COMPANY.md (you are here)
2. Your own `agents/<your-slug>/AGENTS.md`
3. `docs/cdc-bridge-spec.md` — how WeChat ↔ Paperclip channels work
4. `projects/m1-mvp/PROJECT.md` — the immediate 4-week deliverable

---
name: M1 MVP
description: First 4 weeks — ship the minimum viable cross-border surgery booking flow with 4 agents, 5 partner clinics, and a target of 5 paid bookings.
slug: m1-mvp
owner: kbeauty-ceo
---

# M1 MVP — 4 weeks to first 5 paid bookings

## What ships in M1

- **Agents live**: kbeauty-ceo (passive), consultant-cn, clinic-ops-kr, booking-ops
- **Custom skills implemented**: face-procedure-match, kr-clinic-verify, contract-cn-kr
- **Infra**: cdc-bridge (WeChat ↔ Paperclip channels), see `docs/cdc-bridge-spec.md`
- **Supply**: 5 partner clinics signed (across at least 4 different specialties to limit single-source risk)
- **Demand**: 50 inbound WeChat leads (channel: founder posting on Xiaohongshu personally, no `growth` agent yet)
- **Outcome**: 5 deposits paid → 5 surgeries completed → 5 satisfied users

## What is explicitly NOT in M1

- `growth`, `finance-ops`, `trust-safety`, `recovery-90d` agents
- Recovery follow-up beyond manual CS check-ins via WeChat group
- Three-way reconciliation automation (use Notion + manual reconciliation)
- Native iOS app (defer to M6+)
- Xiaohongshu/Douyin paid investment (organic founder posting only)

## Done definition

M1 is done when all of these are true:
1. End-to-end test passes (see verification script in `~/.claude/plans/agent-kbeauty-ai-dynamic-pine.md`)
2. 5 paid surgeries completed with zero medical incidents
3. NPS from those 5 users ≥ 70
4. Founder has run a post-mortem with each agent's recent log + identified the single bottleneck for M2 priority

## Hard budget

- Agent infra costs (LLM calls + storage): ¥3,000/month
- Korean physician consultant retainer: ¥56,000/month
- 24h CS owner: ¥15,000/month
- Founder personal travel to Seoul (1-2 trips during M1): ¥30,000
- ¥500K Make-It-Right reserve: held in escrow, not spent
- ¥30,000 down payment on third-party malpractice insurance
- Total M1 cash burn: ~¥130,000 (excluding insurance reserve and Make-It-Right reserve)

Break-even at 30 paid bookings/month (post-M1).

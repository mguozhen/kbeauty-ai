# KBeauty.ai

> Direct-connect platform between Chinese users and Korean cosmetic surgery clinics. Replacing 30-40% middleman markup with AI-native operations, transparent pricing, and 90-day post-op follow-up.

KBeauty.ai is an [Agent Companies](https://agentcompanies.io/specification) package that runs on [Paperclip](https://github.com/paperclipai/paperclip).

---

## What it does

- **For Chinese users**: book Korean cosmetic surgery at original-clinic pricing with transparent dual-language contracts, AI-driven doctor matching, medical-grade translation, and 90-day post-op follow-up by the operating surgeon.
- **For Korean clinics**: receive direct Chinese patient flow with no agency commission, automated bilingual content marketing, and a Chinese-language CRM/EMR layer included.

The middlemen we displace charge 30-40% on top of original clinic price. Our service fee is ¥1,800 fixed from the user + 8% from the clinic.

---

## How it operates

**Workflow pattern**: hub-and-spoke with mandatory human-in-loop for medical decisions.

```
                    ┌──────────────┐
                    │ kbeauty-ceo  │  weekly P&L + escalations
                    └──────┬───────┘
                           │
           ┌───────────────┼───────────────┐
           ▼               ▼               ▼
    ┌────────────┐  ┌──────────────┐  ┌──────────────┐
    │consultant- │  │clinic-ops-kr │  │ booking-ops  │
    │     cn     │  │              │  │              │
    │ CN intake  │  │ KR supply    │  │ Travel ops   │
    └─────┬──────┘  └──────┬───────┘  └──────────────┘
          │                │                ▲
          │                ▼                │
          │       (slot inventory)          │
          └────────► (deposit paid) ────────┘

    All medical recommendations route through:
      → 韩国主治医师顾问 (human, ≤24h sign-off, mandatory)

    Crisis events (M2+: severity=critical) escalate to:
      → 首尔 ops liaison (human, in-person response)
      → founder
```

## Org chart (M1)

| Slug | Role | Reports to | Skills | Adapter |
|---|---|---|---|---|
| `kbeauty-ceo` | CEO — strategy, escalations, weekly briefs | — | paperclip | claude_local (opus-4-7) |
| `consultant-cn` | 中文医美咨询师 | kbeauty-ceo | face-procedure-match, paperclip | claude_local (opus-4-7) |
| `clinic-ops-kr` | KR clinic supply ops | kbeauty-ceo | kr-clinic-verify, contract-cn-kr, paperclip | claude_local (sonnet-4-6) |
| `booking-ops` | Cross-border travel ops | consultant-cn | paperclip | claude_local (sonnet-4-6) |

**Future agents (M2+)**: `growth`, `finance-ops`, `trust-safety`, `recovery-90d`. Hold-back is intentional — see `projects/m1-mvp/PROJECT.md`.

## Custom skills

| Skill | Purpose |
|---|---|
| `face-procedure-match` | Multimodal face photo + goal → 1-2 candidate procedures (queued for physician review) |
| `kr-clinic-verify` | 보건복지부 registry lookup + physician license validation |
| `contract-cn-kr` | Bilingual surgery service contract with doctor-lock clause and 200% swap penalty |

External skills used by reference: `paperclip` (Paperclip control plane), `browser-use` (clinic registry scraping).

## Non-agent infrastructure

- **`cdc-bridge`** — WeChat ↔ Paperclip channels adapter. Lives in `~/agent-teams/adapters/wechat-cdc-bridge/`. See `docs/cdc-bridge-spec.md`. **Built once, used by every agent that touches user-facing channels.**
- **`~/kbeauty-shared/`** — sibling repo with shared schemas (`procedures.json`, `clinics.json`, `doctors.json`).
- **`~/kbeauty-web/`** — sibling repo with the marketing site (deployed independently for compliance separation).

## Mandatory human nodes (not agents)

| Role | Monthly cost (CNY) | Why irreplaceable |
|---|---|---|
| 在职 韩国 主治医师 顾问 | ¥56K | Legal signatory for all AI medical outputs; CN+KR regulators require a natural-person physician |
| 首尔 ops liaison (driver in 강남) | ¥35K | In-person crisis response, clinic government relations, media-incident first responder |
| 24h 中文 customer success | ¥15K | "Visible human" trust anchor at ¥85K average ticket — non-negotiable in first 18 months |

Total fixed: ¥106K/month. Break-even at ~18 bookings/month (Year 1 target: 1,000).

## Year 1 risk reserves (must be funded at launch)

- ¥30K/year third-party medical malpractice insurance premium (¥2M/case coverage on top of clinic's mandatory cover)
- ¥500K "Make It Right" public-disclosure compensation pool
- Founder personal travel budget for Seoul crisis response (12h flight commitment for any severity-critical case)

## Getting started

Import this company into a running Paperclip instance:

```bash
cd ~/agent-teams
paperclipai company import --from ~/kbeauty.ai
```

Then verify the M1 agents respond:

```bash
# In the Paperclip UI, go to the kbeauty-ai company → consultant-cn channel
# Send: "想做双眼皮，预算 2 万以内，下个月想去" with a face photo attached
# Expect: AI summary + "physician review pending" status within 60s
```

Full M1 verification script: see `~/.claude/plans/agent-kbeauty-ai-dynamic-pine.md` "验证方式 → M1 验证".

## Layout

```
kbeauty.ai/
├── COMPANY.md                          # company root
├── README.md                           # you are here
├── LICENSE                             # MIT
├── .paperclip.yaml                     # adapter + env overrides
├── agents/
│   ├── kbeauty-ceo/AGENTS.md
│   ├── consultant-cn/AGENTS.md
│   ├── clinic-ops-kr/AGENTS.md
│   └── booking-ops/AGENTS.md
├── skills/
│   ├── face-procedure-match/SKILL.md   # M1 scaffold
│   ├── kr-clinic-verify/SKILL.md       # M1 scaffold
│   └── contract-cn-kr/SKILL.md         # M1 scaffold
├── projects/
│   └── m1-mvp/PROJECT.md
└── docs/
    └── cdc-bridge-spec.md              # WeChat ↔ Paperclip adapter spec
```

## License

MIT — see [LICENSE](./LICENSE).

## References

- [Agent Companies Specification](https://agentcompanies.io/specification)
- [Paperclip](https://github.com/paperclipai/paperclip) — orchestration plane
- Plan file: `~/.claude/plans/agent-kbeauty-ai-dynamic-pine.md`
- Sibling repos: `~/kbeauty-web/` (marketing) · `~/kbeauty-shared/` (schemas)

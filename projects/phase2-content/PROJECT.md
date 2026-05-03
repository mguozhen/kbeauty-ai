---
name: Phase 2 — Content Engine
description: AI-driven SEO + Xiaohongshu / Douyin / 知乎 content factory that drives App downloads and educates users on how to choose a Korean clinic without middlemen. Triggers when Phase 1 hits done definition.
slug: phase2-content
owner: kbeauty-ceo
---

# Phase 2 — Content Engine

AI-powered, multi-platform content production that:
1. Pulls SEO long-tail traffic ("双眼皮多少钱", "韩国整形真的便宜吗") into the App
2. Educates users on the structural problems with traditional middlemen (the deepest moat — Phase 3 supply negotiation gets dramatically easier when 100K+ users have read these)
3. Recycles each surgery case (when Phase 3 starts) into 8-10 platform-native posts

## Trigger to start

Phase 1 done definition is met:
- App ≥4.5⭐ / ≥30K evaluations/month / ≥200 leads/month / ≥30 manual referrals / ≥¥30K MRR

Until these are met, **do not start Phase 2**. Premature content is a vanity metric.

## What ships

- `growth` agent (from old M1 plan, deferred to here)
- Content factory built on `~/solvea-content-engine` template (17-node skill graph, already exists)
- Video factory built on `~/autopost.video` pipeline (already exists)
- `multi-platform-publisher` skill (already installed in `~/.claude/skills/`)
- 30 evergreen articles + 50 Xiaohongshu cards + 20 Douyin shorts in first 90 days
- Cloudflare Pages-hosted blog at `kbeauty.ai/zh/blog/` (in-app webview rendered from same source)

## Editorial line (locked)

**Only two content categories.** Anything else is noise.

1. **"为什么不该信中介"** — case-driven exposés of middleman behavior. Categories: 院长亲诊承诺、原院价不透明、术后失联、中介合同陷阱.
2. **"医生选择决策树"** — how to pick a Korean cosmetic surgeon without a middleman. Categories: 韩国流派 (강남 vs 압구정 vs 청담), 医生履历怎么读, before/after 怎么不被骗.

These two angles are **what beautsgo and 美呗 structurally cannot write** because their business model depends on the opacity those topics expose.

## Architecture (composes existing infra)

```
~/solvea-content-engine (17-node skill graph)
    ├── voice/ → KBeauty.ai brand voice (anti-middleman, neutral, evidence-based)
    ├── engine/ → hooks, repurpose, scheduling
    └── platforms/
        ├── xiaohongshu/ (1080×1350 cards, hashtags, casual tone)
        ├── douyin/ (60-90s vertical, captions, viral hooks)
        ├── zhihu/ (long-form, citation-heavy)
        └── wechat-official/ (formal, push notification)

~/autopost.video pipeline → 韩国诊所授权的 before/after 视频中文重剪 (Phase 3 only;
  Phase 2 produces motion graphics + creator commentary, not surgery footage)

~/.claude/skills/multi-platform-publisher → unified publishing
```

## Done definition

- 90 days of consistent content cadence (5 posts/week minimum, 0 missed weeks)
- Top 3 SEO keywords pulling >5K monthly organic search to App download
- App download attribution: ≥40% via content (vs paid + organic word of mouth)
- 1 evergreen post >500K Xiaohongshu views

## Hard budget

- `growth` agent infra: ~¥3K / month (LLM + automation)
- Content production hours (founder + 1 contractor): 15h / week
- No paid distribution budget in Phase 2 — fully organic

## Hard rules

- **Never** mention specific clinic / doctor names by full name in public content (CN 医疗广告法 boundary)
- **Never** quote a specific surgery price tied to a specific clinic publicly (same boundary)
- **Always** include AI-disclosure: "这是 KBeauty.ai 团队 + AI 工具协作生成"
- **Always** route content through `trust-safety` review (Phase 3 only — until then, founder reviews each post)

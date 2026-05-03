# KBeauty.ai

> 用一个 AI 看脸 App，颠覆中韩医美中介行业。

> **战略**：从最轻的入口切入。Phase 1 = 一个 iOS app 给整容建议。Phase 2 = 内容工厂。Phase 3 = 诊所联合服务。
> **不上来就搞重的**——先用 App 攒 5,000+ 真实用户需求数据，再带着流量去谈诊所合作。

---

## 当前阶段：Phase 1 — KBeauty Coach iOS App

完整产品规格：[`docs/app-coach-spec.md`](./docs/app-coach-spec.md)

**4-6 周内交付**：
- iOS 17+ SwiftUI app
- 拍 3 张脸 → 30 秒 AI 分析 → 1-2 项整容建议 + 韩国医生方向
- 5 维评分（对称 / 比例 / 皮肤 / 姿态 / 精神）
- 一键生成小红书 / 抖音分享卡片
- 高意向 lead 异步推到创始人 24h 跟进

**Phase 1 不做**：
- ❌ 韩国诊所合作 / 预约 / 合同
- ❌ 跨境签证 / 机酒 / 接送
- ❌ Paperclip 多 Agent 编排
- ❌ Android / Web / Mini Program

App 代码仓：`~/kbeauty-coach/`（独立 sibling repo，与本目录平级）。

---

## 三阶段路线图

```
Phase 1 (4-6 周)        Phase 2 (3 个月)         Phase 3 (12 周+)
━━━━━━━━━━━━━           ━━━━━━━━━━━━━━           ━━━━━━━━━━━━━━━
AI 看脸 App      →     内容飞轮            →     诊所联合服务 / 跨境
                                                  Marketplace

需求验证               SEO + UGC                  把流量变交易
0 中介负担             低成本流量                  开始抽佣
0 医疗合规风险          反中介叙事                  完整 Agent 编排
                                                
触发条件:              触发条件:                  触发条件:
30K 评估/月            5K+ 用户档案                3 家头部诊所主动来谈
200 lead/月            top-3 SEO 关键词
4.5⭐                  用户分享率 25%+
```

详见 [`projects/phase1-ai-coach/PROJECT.md`](./projects/phase1-ai-coach/PROJECT.md) · [`projects/phase2-content/PROJECT.md`](./projects/phase2-content/PROJECT.md) · [`projects/phase3-marketplace/PROJECT.md`](./projects/phase3-marketplace/PROJECT.md)

每阶段必须满足下一阶段的 trigger 才能往前推。**没满足就老实做当前阶段**——这是项目最重要的反"啥都想做"的约束。

---

## Agents（按阶段激活）

> **Phase 1 不激活任何 Paperclip Agent。** 完整 Agent 设计已 spec 存档，留到 Phase 3 才启用。

| Slug | 角色 | 激活阶段 | Reports to | Skills |
|---|---|---|---|---|
| `kbeauty-ceo` | 周报 + 升级路由 | Phase 3 | — | paperclip |
| `consultant-cn` | 中文医美咨询入口 | Phase 3 | kbeauty-ceo | face-procedure-match, paperclip |
| `clinic-ops-kr` | 韩国诊所供给运营 | Phase 3 | kbeauty-ceo | kr-clinic-verify, contract-cn-kr |
| `booking-ops` | 跨境签证 / 机酒 / 接送 | Phase 3 | consultant-cn | paperclip |
| `growth` | 内容工厂 + 投流 | Phase 2 (半人工) → Phase 4 (全自动) | kbeauty-ceo | multi-platform-publisher, autopost.video |
| `finance-ops` · `trust-safety` · `recovery-90d` | 财务 / 合规 / 术后 | Phase 4+ | kbeauty-ceo | — |

---

## Skills（按阶段实现）

| Skill | Phase 1 | Phase 2 | Phase 3 |
|---|---|---|---|
| `face-procedure-match` | ✅ **完整实现** | — | — |
| `kr-clinic-verify` | spec 占位 | — | ✅ 实现 |
| `contract-cn-kr` | spec 占位 | — | ✅ 实现 |

---

## 三个 sibling repo

| 仓 | 用途 | 状态 |
|---|---|---|
| `~/kbeauty.ai/` | 公司战略 / agent spec / docs（这里） | ✅ scaffolded |
| `~/kbeauty-web/` | 营销站（HTML） | ✅ 已迁移 |
| `~/kbeauty-shared/` | 共享 schema（procedures.json 等） | 🔲 占位 |
| `~/kbeauty-coach/` | iOS app 代码 | 🔲 待 scaffold（下个 session） |

---

## 重要文档

- [`docs/app-coach-spec.md`](./docs/app-coach-spec.md) — Phase 1 iOS app 完整产品规格
- [`docs/positioning-vs-beautsgo.md`](./docs/positioning-vs-beautsgo.md) — 对照 cn.beautsgo.com 的差异化分析
- [`docs/cdc-bridge-spec.md`](./docs/cdc-bridge-spec.md) — WeChat ↔ Paperclip 频道 adapter（Phase 3 才需要）

历史规划（已被本结构取代）：
- `~/.claude/plans/agent-kbeauty-ai-dynamic-pine.md` — 原 M1 8-agent 计划，作为 Phase 3 的参考资料保留

---

## 一句话定位

不是"中介数字化"，是用 AI Agent 把跨境医美的整个 funnel 倒过来——先用 30 秒 App 让 5 万用户得出"我可能想做某项目"的结论，再让 5 万人变成 100 家韩国诊所不可拒绝的诱饵。

## License

MIT — see [LICENSE](./LICENSE).

## References

- [Agent Companies Specification](https://agentcompanies.io/specification)
- [Paperclip](https://github.com/paperclipai/paperclip)

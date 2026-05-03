---
name: face-procedure-match
description: Multimodal AI skill that takes user-uploaded face photos (front + side) plus a stated goal in Chinese, returns a candidate procedure list (≤2 procedures) with anatomical reasoning, and emits a draft for human physician review. Always labels output as 참고용 / 仅供参考. Used by consultant-cn during initial inquiry intake.
---

# face-procedure-match

> **Status: M1 SCAFFOLD — implementation pending**

## Purpose

Triage a Chinese user's surgery inquiry by analyzing their uploaded photos and stated goal, then producing a structured candidate-procedure recommendation that goes to the physician review queue.

## Inputs

- `photos`: 2-5 photos of user's face (front, left ¾, right ¾, optionally top-down for nose, profile for chin)
- `user_goal`: free-text Chinese description of what the user wants ("想让眼睛大一点", "下巴有点短")
- `budget_cny`: optional integer ceiling
- `surgery_window`: optional date range
- `prior_history`: optional string (previous surgeries, allergies, current medications)

## Outputs

```json
{
  "intake_summary": "string (CN, 80字 max)",
  "anatomical_observations": [
    "string (CN, factual only — what the AI sees, not what to do)"
  ],
  "candidate_procedures": [
    {
      "name_cn": "string",
      "name_kr": "string",
      "rationale": "string (CN, why this fits the user's goal)",
      "what_it_does": "string",
      "what_it_does_not_do": "string",
      "typical_recovery_days": int,
      "price_range_cny": [int, int],
      "downside_disclosure": "string (CN, mandatory)"
    }
  ],
  "physician_review_required": true,
  "disclaimer": "本建议为AI参考意见，最终方案以韩国主治医师面诊为准。本建议尚未经持照医师审核。"
}
```

Maximum 2 candidate procedures. Quality over breadth.

## Mandatory behaviors

- **Always** include `downside_disclosure` (recovery time, complications risk, irreversibility).
- **Always** set `physician_review_required: true`. There is no path that bypasses physician sign-off.
- **Never** propose procedures outside KBeauty.ai's regulator-approved scope (no off-label peptides, no looksmaxxing techniques, no procedures requiring overseas medication imports).
- **Never** rate the user's appearance ("you look beautiful, just a small adjustment"). Anatomical observations only.
- **Never** propose more than 2 candidates. If the user's goal is ambiguous, ask `consultant-cn` to clarify before running.

## Implementation TODO (M1)

- [ ] Wire to Claude multimodal (Opus 4.7) for vision + reasoning
- [ ] Build procedure RAG from `~/kbeauty-shared/procedures.json` (M1: seed with 12 most-common: 双眼皮 / 开眼角 / 隆鼻 / 鼻综合 / 鼻翼缩小 / 下颌角 / 颧骨 / 颏成形 / 提眉 / 自体脂肪面填 / 埋线 / 水光)
- [ ] Build procedure → typical-doctor RAG keyed by `clinic-ops-kr`'s verified doctor profiles
- [ ] Output schema validator (zod or pydantic)
- [ ] Physician review queue integration (Paperclip channel: `physician-review`)

## Test cases (write before implementation)

1. **Clear single-procedure inquiry**: "想做双眼皮" + front photo → 1 candidate (双眼皮), 2 sub-options (埋线 vs 切开), correct downsides, queued for review.
2. **Ambiguous goal**: "想变好看" → returns ASK_FOR_CLARIFICATION, no candidates.
3. **Out-of-scope inquiry**: "想用 retatrutide 减脸" → returns OUT_OF_SCOPE with explanation, no candidates.
4. **High-risk anatomical signal** (visible asymmetry, scarring): adds anatomical_observation flag, increases urgency for physician review.
5. **Photo quality too low** (blurry, masked, single-angle): returns ASK_FOR_BETTER_PHOTOS, lists specific shots needed.

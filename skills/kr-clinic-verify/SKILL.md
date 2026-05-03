---
name: kr-clinic-verify
description: Verify a Korean cosmetic surgery clinic against 보건복지부 (Ministry of Health & Welfare) registry, validate physician medical license numbers, check disciplinary records, and produce a structured verification packet for clinic-ops-kr. The single source of truth for whether a clinic is legitimate and whether a doctor really works there.
---

# kr-clinic-verify

> **Status: M1 SCAFFOLD — implementation pending**

## Purpose

When a Korean clinic applies to KBeauty.ai, produce a verification packet that determines whether the clinic enters the active recommendation pool. Used by `clinic-ops-kr` during onboarding and weekly drift checks.

## Inputs

```json
{
  "clinic_name_kr": "string",
  "clinic_name_en": "string (optional)",
  "claimed_registration_number": "string (보건복지부 의료기관 신고번호)",
  "claimed_address": "string (Korean)",
  "claimed_physicians": [
    { "name_kr": "string", "license_number": "string", "specialty": "string" }
  ],
  "marketing_url": "string (optional)"
}
```

## Outputs

```json
{
  "clinic_verified": true | false,
  "registration_status": "active" | "suspended" | "revoked" | "not_found",
  "registration_record": {
    "official_name_kr": "string",
    "registered_address": "string",
    "type": "의료법인" | "개인병원" | "병원",
    "founded_year": int
  },
  "physician_verification": [
    {
      "name_kr": "string",
      "license_number": "string",
      "license_status": "active" | "suspended" | "revoked" | "not_found",
      "actually_at_this_clinic": true | false,
      "specialty_board_certified": true | false,
      "specialty": "string",
      "disciplinary_record_count": int
    }
  ],
  "address_match_score": float,
  "disciplinary_summary_3y": [{ "date": "string", "type": "string", "summary": "string" }],
  "blocking_issues": ["string"],
  "advisory_issues": ["string"],
  "approval_recommendation": "approve" | "conditional" | "reject"
}
```

## Mandatory behaviors

- **Always** verify each claimed physician separately. A clinic with one verified doctor and three unverified is `conditional` — not approve.
- **Always** check the registration is for `의료기관` (medical institution), not `미용업` (beauty business). Beauty businesses cannot legally perform surgery in Korea.
- **Always** include the full disciplinary record summary, even minor administrative warnings.
- **Never** auto-approve. The output is a recommendation; the founder signs final approval.
- **Never** call a clinic verified if their malpractice insurance certificate is missing or expired.

## Data sources

1. 보건복지부 의료기관 검색 (public registry): https://www.mohw.go.kr/menu.es?mid=a10403010100 (web scrape via `browser-use` skill OR via 의료법인 협회 API if available)
2. 의사 면허정보 검색 (physician license registry): https://www.kma.org/ (public, with rate limits)
3. 건강보험심사평가원 (HIRA) for case volume sanity check (publicly published quarterly)

## Implementation TODO (M1)

- [ ] Build a `browser-use` automation for 보건복지부 registry lookup (handles 한글 input + CAPTCHA if any)
- [ ] Wire physician license number lookup
- [ ] Address match: geocode claimed address + registry address, compute Levenshtein + geo distance
- [ ] Cache verifications for 7 days, then re-check (license can be revoked between weekly syncs)
- [ ] Persist results to `~/kbeauty-shared/clinics.json` (single source of truth across all agents)

## Test cases

1. **Known good clinic** (e.g. ID Hospital, BK Plastic Surgery — public information): all checks pass, recommendation = approve.
2. **Claimed clinic that doesn't exist in registry**: registration_status = not_found, recommendation = reject.
3. **Clinic exists but claimed physician is not on staff**: physician_verification flags `actually_at_this_clinic: false`, recommendation = conditional.
4. **Clinic with disciplinary action in last 12 months**: surfaces in `disciplinary_summary_3y`, recommendation = conditional with founder review.
5. **License-suspended physician on roster**: blocking_issue, recommendation = reject (cannot be conditional — even one suspended physician on roster is a clinic-level red flag).

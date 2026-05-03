---
name: contract-cn-kr
description: Generate the dual-language (中文 + 한국어) surgery service contract between a Chinese user and a Korean clinic, with KBeauty.ai listed as 见证人/witness party. Embeds the operating physician's name + license number in the contract body (not just headers) so any doctor swap requires a contract amendment. Includes the KBeauty.ai standard clauses: doctor-swap penalty (200% surgery fee), 90-day post-op revision included, third-party malpractice coverage reference.
---

# contract-cn-kr

> **Status: M1 SCAFFOLD — implementation pending**

## Purpose

Produce a legally enforceable service contract that prevents the most common middleman gotchas:
1. Doctor swap during surgery
2. Hidden price changes
3. Refund policy ambiguity
4. Post-op responsibility black hole

Used by `clinic-ops-kr` (template generation) and `consultant-cn` (per-booking instantiation).

## Inputs

```json
{
  "user": {
    "legal_name_cn": "string",
    "id_passport_number": "string (encrypted in storage)",
    "wechat_handle": "string",
    "emergency_contact": { "name_cn": "string", "phone": "string", "relation": "string" }
  },
  "clinic": {
    "name_kr": "string",
    "name_cn": "string",
    "registration_number": "string",
    "address_kr": "string",
    "representative_kr": "string"
  },
  "operating_physician": {
    "name_kr": "string",
    "name_cn": "string",
    "license_number": "string"
  },
  "procedure": {
    "name_cn": "string",
    "name_kr": "string",
    "scope_description_cn": "string",
    "scope_description_kr": "string"
  },
  "pricing": {
    "total_krw": int,
    "total_cny": int,
    "fx_rate_at_signing": float,
    "deposit_percentage": 30,
    "payment_schedule": "string"
  },
  "scheduled_date": "ISO date",
  "scheduled_location": "string"
}
```

## Outputs

```json
{
  "contract_id": "kb-{yyyy}-{nnnnnn}",
  "pdf_url_cn": "string",
  "pdf_url_kr": "string",
  "pdf_url_combined": "string (preferred for signing)",
  "signing_url": "string (e-signature platform)",
  "expires_at": "ISO datetime (24h from generation)",
  "embedded_clauses": ["doctor-lock", "swap-penalty-200pct", "90d-revision", "malpractice-2m"]
}
```

## Mandatory clauses (non-negotiable, always present)

1. **Doctor-lock clause**: physician name + license number written into the procedure description. Any change requires user's written consent + amended contract.
2. **Swap penalty**: if clinic substitutes the operating physician without prior written user consent, clinic pays user 200% of total surgery fee, refunded within 7 days.
3. **90-day revision**: clinic provides 1 free revision surgery within 90 days if attending physician (not user, not KBeauty.ai) determines revision is medically warranted. Includes clinic-side travel + accommodation reimbursement.
4. **Pricing lock**: total price stated in KRW (primary) and CNY (informational, at signing-day FX). Clinic cannot increase price post-signing for any reason short of written user request for additional procedures.
5. **Refund schedule**:
   - Cancel >14 days before surgery: full refund minus actual KBeauty.ai service costs (visa fees, etc.)
   - Cancel 7-14 days before: 70% refund
   - Cancel <7 days: 30% refund
   - Surgery day no-show by user: 0% refund
   - Surgery cancellation by clinic for any reason: 110% refund (10% inconvenience compensation)
6. **Third-party malpractice insurance reference**: contract notes that KBeauty.ai maintains its own ¥2M/case third-party malpractice insurance separate from clinic's mandatory coverage.
7. **KBeauty.ai role**: explicitly listed as 见证人 / 입회자 (witness party). NOT principal, NOT agent. Disputes are between user and clinic; KBeauty.ai facilitates resolution but does not bear medical liability.
8. **Jurisdiction**: Korean law, Seoul Central District Court for clinic-side disputes; CN law, Shanghai Pudong New District Court for KBeauty.ai service-fee disputes. Bilingual documents legally equal-status.

## Hard rules

- **Never** generate a contract without all mandatory clauses. There is no "lite" version.
- **Never** generate a contract where 中文 and 한국어 versions differ in substance. Translation must be approved by the founder + a qualified bilingual lawyer (not AI alone).
- **Never** include a "convenience swap" clause for the operating physician. Even if the clinic asks. Even if the user agrees. The doctor-lock is the most important promise KBeauty.ai makes.
- **Never** issue a contract with an FX rate older than 24h.

## Implementation TODO (M1)

- [ ] Build the bilingual master template (founder + Korean medical-tourism lawyer review required)
- [ ] Wire to e-signature platform (recommend Lineget for KR + 法大大 for CN, or use DocuSign EU for both)
- [ ] Generate PDF via WeasyPrint with proper CJK font embedding (Source Han Serif)
- [ ] Persist signed contracts to encrypted S3 bucket (region: HK or SG, never US/CN for cross-border data minimization)
- [ ] Webhook on signing-complete → unlock booking-ops handoff

## Test cases

1. **Standard 鼻综合 (rhinoplasty) booking**: contract generates, all 8 clauses present, both languages identical, signing URL valid for 24h.
2. **Attempted doctor-swap clause omission**: contract generation refuses, returns error, logs to compliance channel.
3. **Mismatched user input** (CN name + KR name don't match passport): generation halts with verification request.
4. **FX rate stale (>24h old)**: generation refreshes FX before producing contract.
5. **Clinic with multiple physicians on the procedure**: contract requires user to choose ONE specific physician; cannot list "any of three doctors".

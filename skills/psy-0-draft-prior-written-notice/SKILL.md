---
name: psy-0-draft-prior-written-notice
description: Draft formal Prior Written Notice (PWN) narratives from raw student data using pre-approved templates. Use when drafting PWNs for special education evaluations, IEP/MET meetings, TAP referrals, Section 504 evaluations/plans/reviews, or IEP/504 transfer determinations.
---

# Prior Written Notice Generator

Transform raw student evaluation and meeting data into a formal Prior Written Notice (PWN) narrative using the matching scenario template.

## When to Use

- Drafting a Prior Written Notice for initial or triennial special education determinations or eligibility meetings.
- Drafting PWNs for IEP annual reviews, TAP referrals (SST or parent request), Section 504 plans/reviews, or IEP/504 transfers.

## Directory

Load only the template matching the meeting or evaluation scenario:

- [The initial determination PWN template](assets/pwn-determination-initial.md): initial evaluation determination.
- [The triennial determination PWN template](assets/pwn-determination-triennial.md): re-evaluation/triennial determination.
- [The initial eligibility PWN template](assets/pwn-eligibility-initial.md): initial evaluation eligibility.
- [The triennial eligibility PWN template](assets/pwn-eligibility-triennial.md): triennial re-evaluation eligibility.
- [The IEP annual review PWN template](assets/pwn-eligibility-iep.md): annual IEP review.
- [The TAP SST referral PWN template](assets/pwn-tap-sst.md): TAP notice following an SST referral.
- [The TAP parent request PWN template](assets/pwn-tap-parent-request.md): TAP notice following a parent evaluation request.
- [The transfer IEP/MET PWN template](assets/pwn-transfer-iep.md): transfer IEP/MET determination.
- [The Section 504 determination PWN template](assets/pwn-504-determination.md): initial or re-evaluation Section 504 determination.
- [The Section 504 eligibility/plan PWN template](assets/pwn-504-eligibility.md): Section 504 eligibility or plan.
- [The Section 504 annual review PWN template](assets/pwn-504-review.md): Section 504 annual review or re-evaluation.
- [The transfer Section 504 plan PWN template](assets/pwn-transfer-504.md): transfer Section 504 plan determination.

## Workflow

1. Identify the exact meeting or evaluation scenario from the user's input.
2. Read the single matching template from `assets/`.
3. Populate every placeholder and `??` marker using the provided student data.
4. Apply bolding rules and run the validation checklist.

## Rules

- **Bold dates**: Bold every date (e.g., **01/12/2024**).
- **Bold student name**: Bold the student's name (or `_firstname` when drafting with placeholders) every time it appears.
- **Standard placeholders** (when real student info is not supplied): `_firstname`, `_he/she`, `_He/She`, `_his/her`, `_His/Her`, `_him/her`.
- **Tone**: Professional, objective, and academic.

## Gotchas

- Never leave `??` markers behind. If a specific detail (such as a prior school district) is absent from the input, replace `??` with a neutral context-appropriate phrase such as "the previous district."
- Check every occurrence of the student's name and every date - missing bold formatting on even one instance breaks template compliance.

## Validation

- [ ] Correct scenario template loaded from `assets/`.
- [ ] Zero `??` placeholders remain.
- [ ] Every date and every instance of the student's name is **bolded**.
- [ ] Pronouns match consistently throughout.

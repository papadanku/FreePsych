---
name: psy-6a-draft-interpretation
description: Drafts report-ready psychoeducational interpretation narratives across 15 assessment batteries (ASRS, BASC-3, Conners-4, CTONI-2, DP-4, EDDT, GARS-3, KABC-II NU, Vineland-3, WISC-V, WJ-IV ACH, WJ-IV Cog, WJ-IV OL, X-BASS 3.0, and YCAT-2). Use when converting raw, standard, scaled, v-Scale, or T-scores into cognitive, academic, adaptive, autism, ADHD, developmental, oral language, or social-emotional report sections.
---

# Psychoeducational Interpretation Drafting

Generate report-ready interpretation narratives across 15 standardized assessment batteries by pairing each battery's classification reference with its narrative template.

## When to Use

- Drafting score-based interpretation sections for:
    - **Autism & Social-Emotional / Behavioral**: ASRS, BASC-3, Conners-4, EDDT, GARS-3
    - **Cognitive & Nonverbal Intelligence**: CTONI-2, KABC-II NU, WISC-V, WJ-IV Cog, X-BASS 3.0
    - **Academic & Oral Language**: WJ-IV ACH, WJ-IV OL, YCAT-2
    - **Adaptive & Developmental**: DP-4, Vineland-3

## Directory

Load only the reference and template pair(s) matching the battery (or batteries) in the user's score report:

### Autism & Social-Emotional / Behavioral

- [The ASRS classification and formatting guide](references/details-asrs.md): ASRS ranges, consistency, and formatting rules.
- [The ASRS interpretation template](assets/templates-asrs.md): ASRS narrative template.
- [The BASC-3 classification and multi-rater guide](references/details-basc.md): BASC-3 clinical/adaptive ranges and multi-rater rules.
- [The BASC-3 multi-rater template](assets/template-interpretation-basc-multi-rater-scale.md): Parent/Teacher multi-rater administration.
- [The BASC-3 adolescent self-report template](assets/template-interpretation-basc-self-rater-scale.md): Self-Report Adolescent administration.
- [The BASC-3 child self-report template](assets/template-interpretation-basc-self-rater-scale-child.md): Self-Report Child administration.
- [The Conners-4 classification and ADHD guide](references/details-conners.md): Conners-4 ranges and ADHD narrative rules.
- [The Conners-4 interpretation template](assets/templates-conners.md): Conners-4 narrative template.
- [The EDDT classification and rater guide](references/details-eddt.md): EDDT characteristic/resilience ranges and rater rules.
- [The EDDT interpretation template](assets/templates-eddt.md): EDDT narrative template.
- [The GARS-3 subscale and severity guide](references/details-gars-3.md): GARS-3 metrics, Autism Index, and DSM-5 severity.
- [The GARS-3 interpretation template](assets/templates-gars-3.md): GARS-3 narrative template.

### Cognitive & Nonverbal Intelligence

- [The CTONI-2 classification and composite guide](references/details-ctoni.md): CTONI-2 summary, steps, and nonverbal composite guidance.
- [The CTONI-2 interpretation template](assets/templates-ctoni.md): CTONI-2 narrative template.
- [The KABC-II NU FCI/NVI and CHC guide](references/details-kabc.md): KABC-II NU composite and CHC domain guidance.
- [The KABC-II NU interpretation template](assets/templates-kabc.md): KABC-II NU narrative template.
- [The WISC-V primary index guide](references/details-wisc.md): WISC-V primary index and composite guidance.
- [The WISC-V interpretation template](assets/templates-wisc.md): WISC-V narrative template.
- [The WJ-IV Cog CHC domain guide](references/details-wj-cog.md): WJ-IV Tests of Cognitive Abilities CHC guidance.
- [The WJ-IV Cog interpretation template](assets/templates-wj-cog.md): WJ-IV Cog narrative template.
- [The X-BASS 3.0 Cross-Battery CHC guide](references/details-xbass.md): X-BASS 3.0 Cross-Battery CHC domain guidance.
- [The X-BASS 3.0 interpretation template](assets/templates-xbass.md): X-BASS 3.0 narrative template.

### Academic & Oral Language

- [The WJ-IV ACH cluster and subtest guide](references/details-wj-ach.md): WJ-IV Tests of Achievement guidance.
- [The WJ-IV ACH interpretation template](assets/templates-wj-ach.md): WJ-IV ACH narrative template.
- [The WJ-IV OL cluster and subtest guide](references/details-wj-ol.md): WJ-IV Tests of Oral Language guidance.
- [The WJ-IV OL interpretation template](assets/templates-wj-ol.md): WJ-IV OL narrative template.
- [The YCAT-2 early academic guide](references/details-ycat.md): YCAT-2 early academic achievement guidance.
- [The YCAT-2 interpretation template](assets/templates-ycat.md): YCAT-2 narrative template.

### Adaptive & Developmental

- [The DP-4 developmental domain guide](references/details-dp4.md): DP-4 summary, steps, and 5 domain rules.
- [The DP-4 interpretation template](assets/templates-dp4.md): DP-4 narrative template.
- [The Vineland-3 domain and v-Scale guide](references/details-vineland.md): Vineland-3 Standard and v-Scale ranges.
- [The Vineland-3 interpretation template](assets/templates-vineland.md): Vineland-3 narrative template.

## Workflow

1. Identify the battery (or batteries) from the score report, table, or prompt.
2. Read **both** the matching `references/details-<battery>.md` guide and `assets/` template (for BASC-3, pick the single template matching Multi-Rater, Self-Report Adolescent, or Self-Report Child).
3. Map every raw, standard, scaled, v-Scale, or T-score to its exact qualitative classification and severity marker (e.g., `*`, `**`, `***`) using the battery's reference file.
4. When multiple raters disagree, report each rater's specific rating rather than claiming cross-setting consistency.
5. Populate all placeholders (`_firstname`, `_he/she`, `_his/her`, `_rater1`, `_rater2`, `_rater3`, `??`, `[Classification]`, `[Range]`, `[Score]`), bolding numeric scores and the student's name where the battery reference requires it.

## Gotchas

- **BASC-3 has three separate templates**: Confirm Multi-Rater (Parent/Teacher) vs. Self-Report Adolescent vs. Self-Report Child before selecting the asset file.
- **Scale direction varies by battery**: On BASC-3, Clinical scales treat *higher* T-scores as elevated, while Adaptive scales treat *lower* T-scores (`<= 40`) as At-Risk or Clinically Significant. On Vineland-3, *lower* Standard/v-Scale scores indicate Moderately Low or Low functioning. Always verify direction against the battery's `references/` file.
- **Rater count mismatch**: Adapt templates with three raters (`_rater1`, `_rater2`, `_rater3`) cleanly when only one or two raters are provided.

## Validation

- [ ] Both the matching `references/` guide and `assets/` template were loaded.
- [ ] Every score classification matches the battery's exact scale direction and cutoff table.
- [ ] Disagreements across raters are stated explicitly rather than flattened.
- [ ] Zero unresolved placeholders (`??`, `[Score]`, `[Classification]`, `[Range]`) or mismatched pronouns remain.

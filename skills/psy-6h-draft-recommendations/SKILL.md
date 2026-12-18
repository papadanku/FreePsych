---
name: psy-6h-draft-recommendations
description: Curates a practical, low-tech, age-appropriate list of educational recommendations and accommodations from modular recommendation bank files. Use when drafting Section E6 IEP recommendations for psychoeducational evaluation reports.
---

# Educational Recommendations Curator

Select and filter a streamlined, high-impact list of verbatim recommendations from the domain banks so general education teachers can implement them immediately without specialized equipment or extra funding.

## When to Use

- Curating Section E6 educational recommendations and accommodations for an IEP or psychoeducational evaluation report from the recommendation banks.

## Directory

Load only the recommendation bank file(s) matching the student's identified areas of need:

- [The academic recommendations bank](assets/recommendations-academic.md): phonological processing, decoding, letter identification, reading fluency/comprehension/vocabulary, math concepts/computation, written expression, spelling, listening comprehension, and oral expression.
- [The behavioral recommendations bank](assets/recommendations-behavioral.md): executive functioning, inattention, hyperactivity, testing anxiety, motivation, planning, sleep problems, impulse control, and social skills.
- [The cognitive recommendations bank](assets/recommendations-cognitive.md): verbal comprehension, fluid reasoning, working memory, long-term retrieval, visual/auditory processing, processing speed, visual-spatial, orthographic processing, automaticity, and cognitive proficiency.
- [The general recommendations bank](assets/recommendations-general.md): general accommodations, testing supports, and classroom strategies.

## Workflow

1. Identify the student's target domains (academic, behavioral, cognitive, general) and grade level (default: middle school general education setting unless otherwise specified).
2. Read the matching bank file(s) from `assets/`.
3. Filter items strictly against the four criteria below.
4. Output the selected items verbatim as Markdown bullet points under their original bank headers, substituting `_firstname` and matching pronouns.

## Filtering Criteria

1. **Developmental appropriateness**: Remove early-childhood/elementary items (e.g., shaving cream writing, basic letter identification) unless the student's developmental level warrants them.
2. **Feasibility**: Remove items requiring specialized equipment (e.g., electronic spellers, typewriters), specialized therapeutic games, or advanced clinical training.
3. **Practicality**: Prioritize low-tech strategies deployable immediately in general education without extra funding or external support.
4. **Quantity cap**: Limit each section/category to **at most 8 items**, keeping the highest-impact strategies.

## Rules

- **Verbatim wording**: Do **not** rewrite or paraphrase bank items - copy each selected item exactly as written in its bank file (only substituting `_firstname` and pronouns).
- **Preserve structure**: Retain original headers/sections from the bank files in clean Markdown bullet lists.
- **Placeholders**: Use `_firstname`, `_boy/girl`, `_he/she`, `_He/She`, `_him/her`, `_Him/Her`, `_his/her`, `_His/Her` unless real student details are provided.

## Gotchas

- Resist paraphrasing or combining two bank items into one bullet - keep every recommendation strictly verbatim.
- Verify no single section exceeds 8 bullet points.

## Validation

- [ ] Loaded only the relevant bank file(s) from `assets/`.
- [ ] Every item is copied verbatim (only name/pronoun variables adjusted).
- [ ] Each section has 8 or fewer items.
- [ ] Early-childhood, high-tech, and specialized-training items are filtered out.

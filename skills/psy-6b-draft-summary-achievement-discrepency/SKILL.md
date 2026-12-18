---
name: psy-6b-draft-summary-achievement-discrepency
description: Drafts the Summary and Determination section of a psychoeducational report using the Severe Discrepancy model for Specific Learning Disability (SLD) identification. Use when evaluation summaries compare broad cognitive scores with academic achievement via a state regression table.
---

# Evaluation Summary Generator (Severe Discrepancy Model)

Generate the formal "Summary and Determination" narrative using the Severe Discrepancy ability-achievement regression model.

## When to Use

- Drafting the Summary and Determination section when the district uses the Severe Discrepancy model for SLD identification.

## Workflow

1. Extract student grade, service duration, broad cognitive score, predicted achievement score from the regression table, actual low academic areas, and eligibility determination.
2. Populate the template below, ensuring the conclusion accurately reflects whether a severe discrepancy exists.
3. Bold every instance of the student's name and verify placeholder substitution.

## Rules

- **Bold student name**: Bold `_firstname` (or the student's name) every time it appears.
- **Exact structure**: Preserve the two-paragraph template structure below.
- **Determination accuracy**: Adjust the "constitutes a severe discrepancy" / "meets the criteria" phrasing if the regression comparison shows no severe discrepancy.
- **Style**: Plain English and active voice.
- **Placeholders**: Substitute `_firstname`, `_boy/girl`, `_he/she`, `_He/She`, `_him/her`, `_His/Her`, and `??` (grade level and service length, e.g., "the past three years" or "initial evaluation").

## Template

```text
_firstname is a ?? grader attending Orangewood School in the Washington Elementary School District. _firstname is due for _his/her triennial review of educational data. The evaluation aims to determine current functional, behavioral, and academic skill levels, as well as the presence of a suspected disability. _firstname has received special educational services for a ??.

The District uses a Severe Discrepancy model for SLD identification. This model compares a student's broad intellectual ability with their actual academic achievement scores to determine if a significant gap exists that cannot be explained by other factors. According to the current evaluation, _firstname obtained a broad cognitive score of [Insert SS]. Based on the state-approved regression table, this cognitive level predicts an achievement score of [Insert Predicted Score]. _firstname's actual achievement scores in the areas of [Insert Low Academic Areas] fall significantly below this prediction. This gap constitutes a severe discrepancy between _his/her intellectual ability and academic achievement. Consequently, _firstname meets the criteria for special education services as a student with a specific learning disability in the areas of [Insert Specific SLD Areas]. The MET team will convene to discuss the results of this assessment and determine _firstname's appropriate eligibility and educational placement. As always, the team must review all relevant information before deciding on appropriate educational programming for _firstname.
```

## Gotchas

- The template defaults to "Orangewood School in the Washington Elementary School District" and a triennial review - replace these if the user supplies a different school, district, or evaluation type.
- Never fabricate the predicted achievement score; use only the value from the provided regression table.

## Validation

- [ ] Both `??` markers and all bracketed score/area fields are replaced.
- [ ] Every occurrence of the student's name is **bolded**.
- [ ] Predicted vs. actual score comparison accurately supports the stated eligibility conclusion.

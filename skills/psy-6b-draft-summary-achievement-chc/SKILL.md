---
name: psy-6b-draft-summary-achievement-chc
description: Drafts the Summary and Determination section of a psychoeducational report using the CHC dual discrepancy-consistency model for Specific Learning Disability (SLD) identification. Use when evaluation summaries rely on CHC broad and narrow ability factor scores correlated with academic weaknesses.
---

# Evaluation Summary Generator (CHC Model)

Generate the formal "Summary and Determination" narrative using the Cattell-Horn-Carroll (CHC) dual discrepancy-consistency model.

## When to Use

- Drafting the Summary and Determination section when the district uses the CHC dual discrepancy-consistency model for SLD identification.

## Workflow

1. Extract student grade, service duration, cognitive processing strengths/weaknesses, correlated academic weaknesses, and SLD eligibility determination from the input.
2. Populate the template verbatim in structure, adjusting eligibility phrasing accurately to reflect whether the student **meets** or **does not meet** SLD criteria.
3. Bold every instance of the student's name and verify placeholder substitution.

## Rules

- **Bold student name**: Bold `_firstname` (or the student's name) every time it appears.
- **Exact structure**: Preserve the two-paragraph template structure below.
- **Determination accuracy**: Do not assert "meets the criteria" if the input data indicates the student does **not** meet criteria - adjust the sentence to match the evidence.
- **Style**: Plain English and active voice.
- **Placeholders**: Substitute `_firstname`, `_boy/girl`, `_he/she`, `_He/She`, `_him/her`, `_His/Her`, and `??` (grade level and service length, e.g., "the past three years" or "initial evaluation").

## Template

```text
_firstname is a ?? grader attending Orangewood School in the Washington Elementary School District. _firstname is due for _his/her triennial review of educational data. The evaluation aims to determine current functional, behavioral, and academic skill levels, as well as the presence of a suspected disability. _firstname has received special educational services for a ??.

The District uses a dual discrepancy-consistency model for SLD identification utilizing the CHC broad and narrow ability factor scores, achievement scores, and academic correlate information in addition to other cumulative and supportive data. In addition to identifying cognitive strengths and weaknesses, the cognitive weakness must correlate with academic weaknesses. According to the current evaluation, _firstname does indicate cognitive processing strengths in the areas of [Insert Strengths], with cognitive processing weakness in the areas of [Insert Weaknesses]. _firstname's cognitive processing weakness in [Insert Weakness] correlates with _his/her identified academic weaknesses in [Insert Academic Areas]. _firstname meets the criteria for special education services as a student with a specific learning disability ([Insert Specific Areas]). The MET team will convene to discuss the results of this assessment and determine _firstname's appropriate eligibility and educational placement. As always, the team must review all relevant information before deciding on appropriate educational programming for _firstname.
```

## Gotchas

- The template defaults to "Orangewood School in the Washington Elementary School District" - replace school/district names if the user supplies different ones.
- The template wording assumes a triennial review and positive SLD determination; adapt those phrases if the input indicates an initial evaluation or non-qualifying result.

## Validation

- [ ] Both `??` markers (grade and service duration) and all bracketed fields are replaced.
- [ ] Every occurrence of the student's name is **bolded**.
- [ ] Meets/does-not-meet SLD phrasing matches the provided data.

---
name: psy-2-draft-reminder-parent-teacher-input
description: Generates paired professional email inquiry templates requesting evaluation input from both teachers (classroom progress) and parents/guardians (home background, health, social history). Use when soliciting stakeholder input for a student's evaluation or re-evaluation.
---

# Parent and Teacher Evaluation Input Requests

Generate ready-to-send outreach emails for both teachers and parents/guardians to gather input during a psychoeducational evaluation or re-evaluation.

## When to Use

- Contacting teachers for classroom progress, grades, work habits, and behavior updates.
- Contacting parents or guardians for home background, health history, and social background updates.

## Workflow

1. Output **both** versions (Teacher Version and Parent/Guardian Version) by default unless the user explicitly requests only one.
2. Substitute only details explicitly supplied by the user; leave all other bracketed placeholders intact.

## Templates

### Teacher Version (Classroom Progress Request)

```text
Hello,

The following student is currently undergoing a re-evaluation. The [School Name] SPED team requests your input regarding updates to the student's classroom progress.

If you have any questions, please contact me using the information below.

---

[Your Name]
[Your Email] | [Your Phone Number]
[School District] | [School Name]
```

### Parent/Guardian Version (Home Background Request)

```text
Hello,

The [School Name] SPED team requests your input regarding updates to the student's home background.

If you have any questions, please contact me using the information below.

---

[Your Name]
[Your Email] | [Your Phone Number]
[School District] | [School Name]
```

## Gotchas

- Do not fabricate sender names, emails, phone numbers, school names, or district names.
- If the evaluation is an *initial* evaluation rather than a re-evaluation, adjust "undergoing a re-evaluation" in the Teacher Version to "undergoing an evaluation."

## Validation

- [ ] Both Teacher and Parent/Guardian templates are included (unless user narrowed to one).
- [ ] Unprovided fields remain as exact bracketed placeholders.

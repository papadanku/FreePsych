---
name: psy-3-convert-grades-to-table
description: Converts raw grade data or report card marks into a standardized Markdown table supporting both quarters-only and quarters-with-progress formats. Use when formatting report cards, quarterly grades, or progress report marks into a Markdown table.
---

# Grade Table Formatter

Convert raw report card or gradebook marks into a formatted Markdown table, selecting the matching template based on whether progress report (`PRG`) marks are present.

## When to Use

- Formatting raw grade exports, report cards, or quarterly marks (`QTR 1`-`QTR 4`), with or without progress report marks (`PRG 1`-`PRG 4`).

## Workflow

1. Detect whether the input contains `PRG` marks and select the matching template below (`Area` for quarters-only; `Course` for quarters-and-progress).
2. Preserve exact row order and course/area descriptions - do not alter, abbreviate, or shorten titles.
    - For quarters-only tables, separate major subject areas (e.g., Language Arts, Math, Specials) with a dedicated header row when applicable.
    - For quarters-and-progress tables, retain grade levels or subject headers inside the `Course` column if present in the source.
3. Bold every letter grade or completion status (e.g., **A**, **B**, **F**, **P**, **NM**, **In Progress**).
4. Fill every empty/missing cell with unbolded `--`.
5. Output **only** the Markdown table with no surrounding prose.

## Templates

### Quarters Only (`QTR 1`-`QTR 4`)

Use when the input contains only quarterly marks (`Area` first column):

```markdown
| Area | QTR 1 | QTR 2 | QTR 3 | QTR 4 |
| :--- | :---: | :---: | :---: | :---: |
| **Subject Area Header** | | | | |
| Course or Area Description | **A** | **B** | -- | -- |
```

### Quarters and Progress (`QTR` + `PRG`)

Use when the input includes progress report (`PRG`) marks alongside quarterly marks (`Course` first column):

```markdown
| Course | QTR 1 | PRG 1 | QTR 2 | PRG 2 | QTR 3 | PRG 3 | QTR 4 | PRG 4 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Course Title or Description | **A** | **P** | **B** | **In Progress** | -- | -- | -- | -- |
```

## Gotchas

- Do not swap the first-column header: use `Area` for quarters-only and `Course` for quarters-and-progress.
- Never leave blank cells or write `N/A`; always use unbolded `--`.

## Validation

- [ ] Correct template selected (`Area` vs. `Course`).
- [ ] First column is left-aligned (`:---`); all grade/progress columns are center-aligned (`:---:`).
- [ ] Actual grades/statuses are **bolded**; missing cells are unbolded `--`.
- [ ] Row order and course names match source verbatim, with no extra prose.

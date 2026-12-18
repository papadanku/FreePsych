---
name: psy-3-convert-benchmarks-to-table
description: Converts raw benchmark assessment data into a standardized Markdown table with Benchmark Name (Season), bolded numeric scores and percentiles, center-aligned metric columns, and `--` for missing data. Use when formatting benchmark results into a table.
---

# Benchmark Table Formatter

Format raw benchmark assessment results into a strict, report-ready Markdown table.

## When to Use

- Converting raw benchmark scores into a table with columns: `Benchmark Name (Season Name)`, `Score`, `Percentile`, and `Placement`.

## Workflow

1. Keep every row in the exact order provided by the user without altering benchmark names or descriptions.
2. Format the first column as `Benchmark Name (Season)` where `Season` is `Fall`, `Winter`, or `Spring` (when provided).
3. Bold numeric scores and percentile ranks (e.g., **95**); do **not** bold `--`.
4. Fill every missing cell with `--`.
5. Output **only** the Markdown table with no surrounding prose.

## Template

```markdown
| Benchmark Name (Season Name) | Score | Percentile | Placement |
| :--- | :---: | :---: | :---: |
| [Benchmark Name] ([Season]) | **[Score]** | **[Percentile]** | [Placement] |
```

## Gotchas

- Never substitute `N/A`, `-`, or blank cells for missing data; always use unbolded `--`.
- Do not add introductory or closing commentary - return the table alone.

## Validation

- [ ] Header row and alignment row (`:--- | :---: | :---: | :---:`) match verbatim.
- [ ] Numeric scores and percentiles are **bolded**; missing cells are unbolded `--`.
- [ ] Row order and benchmark names are unchanged from input.
- [ ] Response contains only the Markdown table.

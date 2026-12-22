---
name: engineering-reports
description: Create, organize, present, and maintain persistent engineering reports for a software project, including code-review, security, testing, and architecture reports. Use when asked to generate a new engineering report, turn findings or analysis into a durable HTML report, update report indexes, or add a new report category. Reports are self-contained offline HTML stored under reports/ with dated category and year indexes.
---

# Engineering Reports

## Purpose

Define a reusable, project-independent standard for producing and maintaining engineering reports. Apply this skill whenever an engineering analysis—such as a code review, security assessment, test report, or architecture review—must be delivered as a durable project artifact rather than a chat response or temporary file.

Reports are stored in the project repository under `reports/`. Each execution creates a new report; existing reports and indexes are preserved and extended.

## Supported Categories

| Category | Directory | Focus |
|---|---|---|
| Code review | `reports/code-review/` | Correctness, security, maintainability, performance, and change quality findings |
| Security | `reports/security/` | Vulnerabilities, exposure, threat paths, severity, and remediation |
| Testing | `reports/testing/` | Test scope, results, failures, coverage gaps, and reproducibility evidence |
| Architecture | `reports/architecture/` | System structure, boundaries, data flow, tradeoffs, risks, and recommendations |

This list is extensible. Future categories use the same directory layout, naming, index, and preservation rules. Use a short lowercase kebab-case directory name (for example, `reports/performance/`). When adding a category, create its directory and category-level `index.html`; updating this table is optional but recommended for discoverability.

## Directory Structure

All reports live under the project root using this layout:

```text
reports/
├── code-review/
│   ├── index.html
│   └── YYYY/
│       ├── index.html
│       └── MM/
│           └── YYYY-MM-DD-HHmm.html
├── security/
│   ├── index.html
│   └── YYYY/
│       ├── index.html
│       └── MM/
│           └── YYYY-MM-DD-HHmm.html
├── testing/
│   └── ...
└── architecture/
    └── ...
```

- `reports/<category>/index.html` is the category-level index and lists all years that have reports.
- `reports/<category>/YYYY/index.html` is the year-level index and lists every report for that year.
- `reports/<category>/YYYY/MM/YYYY-MM-DD-HHmm.html` is an individual report.
- Do not create month-level index files unless a future standard explicitly adds them.
- Use POSIX-style relative links in all generated HTML so the tree remains portable.

## Mandatory Rules

1. Every report execution creates a new, independently accessible HTML file.
2. Never overwrite an existing report file.
3. Every report must be a self-contained HTML document that works offline.
4. Preserve all original findings, technical evidence, file paths, line numbers, severity levels, impacts, and recommendations.
5. Never invent findings or technical evidence. Distinguish observed facts from inference, assumptions, and proposed remediation.
6. Use a professional, responsive, readable interface.
7. Add appropriate navigation and filtering when relevant to the report type, while keeping the complete static report readable without interaction.
8. Maintain a category-level `index.html` listing all available years.
9. Maintain a year-level `index.html` listing all reports for that year.
10. Sort all indexes by date, newest first.
11. Use relative links so reports and indexes remain portable.
12. Do not modify application source code while generating reports.
13. Never automatically delete old reports or remove their index entries.
14. If a report already exists for the current timestamp, generate a unique filename instead of overwriting it.

## Naming and Collision Handling

- Use `YYYY-MM-DD-HHmm.html` for the report filename, based on the report's generation timestamp.
- Record the full timestamp, including timezone or UTC offset, in the report metadata so ordering and reproducibility are unambiguous.
- Before writing, check whether the target path exists.
- If it exists, append a numeric suffix before the extension: `YYYY-MM-DD-HHmm-2.html`, then `YYYY-MM-DD-HHmm-3.html`, and so on until the name is unique.
- Include the final unique filename in the year index and the completion summary.
- Updating an existing index file is expected maintenance; only report files are append-only.

## Report HTML Contract

Each report must be a complete standalone document:

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Specific report title and category</title>
</head>
<body>
  ...
</body>
</html>
```

Include:

- A clear title and report metadata header: category, generated timestamp and timezone, source revision or snapshot identity, scope, and status/count summary when available.
- A leading summary or conclusion so an asynchronous reader can understand the result immediately.
- The complete report body with every finding, measurement, result, or architectural observation from the source material.
- For each finding or result where applicable: identifier, title, severity/status, affected location with file path and line numbers, technical evidence, impact, and recommendation.
- Evidence and limits: what was inspected, what was inferred, and what was not checked or could not be verified.
- A source index or evidence locator list with paths, line ranges, revisions, commands, datasets, or other stable references supplied by the source material.
- Navigation back to the year index (`../index.html`) and category index (`../../index.html`), plus visible breadcrumb-style context where helpful.
- Footer or metadata noting generation time and that application source code was not modified.

Presentation requirements:

- Inline all CSS, JavaScript, SVG, and essential assets. Do not rely on CDNs, remote fonts, remote images, external stylesheets, `fetch`, XHR, WebSockets, or a server.
- Use system fonts and accessible semantic HTML: correct heading hierarchy, landmarks, labels, keyboard-operable controls, visible focus states, sufficient contrast, and readable line lengths.
- Make layouts responsive from narrow mobile widths through desktop widths without horizontal page overflow; use scroll regions for wide tables or code.
- Include print-friendly styles that hide interactive controls and reveal all report findings.
- Keep interaction optional and purposeful. Any filter, toggle, or navigation control must immediately update visible content and must not hide the report's main conclusion, evidence, or accessibility of the full static document.

Category-specific presentation:

- **Code review:** Severity/axis filter where useful; findings ordered by impact; locations, impact, and proposed fixes preserved. Retain the severity vocabulary from the source review (for example, Critical, Required, Optional/Consider, Nit, FYI) if provided.
- **Security:** Severity/risk, affected assets, evidence, impact, remediation, and verification guidance; include status or CVSS data only when supplied.
- **Testing:** Scope, environment, commands or inputs, pass/fail/skipped counts, suite-level breakdown, failure evidence, logs, and coverage/reproducibility gaps.
- **Architecture:** System context, major components and boundaries, representative flows, constraints, tradeoffs, risks, and recommendations; use inline SVG or structured tables where spatial relationships matter.
- **Future categories:** Apply the same report contract and include navigation/filtering that matches the category's reader questions.

## Index Contracts

### Category index: `reports/<category>/index.html`

- Lists every available year for that category, newest first.
- Links each year to its year index using a relative URL: `YYYY/index.html`.
- Shows enough context to scan the history, such as report counts per year and the latest report date/title if available.
- Includes a link back to the project root or reports overview only if one exists; do not invent broken links.
- Never removes a year listing or historical report entry.

### Year index: `reports/<category>/YYYY/index.html`

- Lists every report for that year, sorted newest first by report date and time.
- Links each report using a relative URL from the year directory: `MM/YYYY-MM-DD-HHmm.html` (including any collision suffix, for example `MM/2026-12-22-1430-2.html`).
- Displays each report's timestamp, title, and a concise source-derived summary, plus finding/result counts or severity totals when available.
- Includes a link to the category index (`../index.html`) and links to adjacent years when they exist.
- Retains entries for all older reports in that year; new reports are added without rewriting or deleting historical entries.
- If a year index is missing, create it by listing all existing reports in that year from the report tree; do not discard reports that cannot be parsed. If metadata cannot be recovered, link the report with its filename as the title.

Use the same relative-link rules throughout:

- From `reports/<category>/index.html` to `reports/<category>/2026/index.html`: `2026/index.html`
- From `reports/<category>/2026/index.html` to a report: `12/2026-12-22-1430.html`
- From a report to the year index: `../index.html`
- From a report to the category index: `../../index.html`

Never use absolute filesystem paths, leading `/` project paths, `file://` URLs, or external URLs for internal navigation.

## HTML Presentation Integration

If the `html-artifacts` skill is available in the current environment, load it and use it for HTML presentation design, component conventions, visual validation, and offline packaging. When using it:

- Treat this skill as authoritative for report storage location, dated filenames, category/year indexes, preservation rules, and report metadata.
- Produce durable report files in the project's `reports/` tree rather than temporary artifacts.
- Follow its evidence-grounding, static-completeness, responsive, accessibility, and browser-validation practices where applicable.

If `html-artifacts` is unavailable, this skill remains fully functional: generate the standalone offline HTML directly with inline CSS and JavaScript, system typography, semantic responsive markup, and manual validation. Do not add a dependency on `html-artifacts` or block report generation when it is missing.

## Workflow

Whenever this skill is invoked:

1. **Identify the report type and source material.**
   - Determine the category (or new category) and the exact source material: review findings, scan output, test logs, architecture notes, diffs, revisions, or user-provided analysis.
   - Confirm the authoritative scope, revision, and any input constraints.

2. **Understand the source material completely before generating HTML.**
   - Read all supplied findings, evidence, paths, line numbers, severities, impacts, and recommendations.
   - Inspect supporting source files when needed to verify locators and technical accuracy.
   - Do not invent missing findings, evidence, line numbers, or results. Preserve source severity labels and findings verbatim in meaning and detail; summarizing is allowed only alongside complete preserved details.
   - If required inputs are missing or ambiguous, ask a concise clarifying question or explicitly record the limitation in the report rather than fabricating content.

3. **Determine the category and output directory.**
   - Resolve the category directory, `YYYY/MM/` path, generation timestamp, and filename.
   - Apply collision handling if the filename already exists.
   - Create missing category/month directories and indexes as needed. Never modify application source code.

4. **Generate the standalone HTML report.**
   - Build the complete self-contained report at the chosen path.
   - Include metadata, summary, all findings/evidence, navigation, optional relevant filtering, source index, limits, and print/accessibility support.
   - Write the report once under its unique filename; never overwrite an existing report.

5. **Update the category and year indexes.**
   - Add or update the report entry in `reports/<category>/YYYY/index.html`.
   - Add the year in `reports/<category>/index.html` if it is new.
   - Keep all entries sorted newest first, preserve all historical entries, and verify relative links.
   - Ensure the report links back to its year and category indexes.

6. **Validate all links, report contents, and HTML structure.**
   - Verify every relative link resolves to an existing file and every report is reachable from its category and year indexes.
   - Confirm the report preserves all source findings, technical evidence, locations, severities, impacts, and recommendations; compare against the source material.
   - Check the document shell, heading hierarchy, unique IDs, labels, keyboard access, responsive layout at narrow and wide widths, offline operation with no external requests, and console/runtime errors.
   - Exercise navigation and filters where present; confirm the full static report remains readable when JavaScript is unavailable or controls are hidden for print.
   - Check filename uniqueness, index ordering, and that no existing report was overwritten or deleted. If a browser or validation tool is unavailable, perform all feasible static checks and note the limitation in the completion summary.

7. **Return the generated report path and a short summary.**
   - Report the project-relative path of the new report and the updated index paths.
   - Summarize category, timestamp/filename (including any collision suffix), key scope/result, and validation performed.
   - Mention any source gaps or validation limitations without inventing results.

## Maintaining and Extending Reports

- New reports are additive. Never delete, overwrite, or silently rewrite historical reports.
- Index maintenance must preserve every existing report entry; do not prune entries even if a report was not re-validated during the current run.
- Keep report metadata consistent across categories so indexes can sort and summarize reports reliably.
- When introducing a new report category, follow the same `reports/<category>/YYYY/MM/YYYY-MM-DD-HHmm.html` layout and category/year index contracts.
- If an existing report or index contains user-authored edits, preserve them and make only the additions or link updates required by the current invocation.

## Completion Output

A finished invocation should return:

1. The new report path, relative to the project root.
2. The updated category index and year index paths.
3. A brief summary of the report category, scope, key result, and validation performed.

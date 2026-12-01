---
name: ddd-reports
description: Trace IMS report, statement, dashboard, export and PDF implementations for the DDD Reports & Reconciliations tab.
---

# Reports & Reconciliations sheet analysis

## Workflow

0. Follow the Read Me sequencing for workbook discovery: Apps baseline, Screens/Endpoints/Data Stores/Integrations per app (Document Center Web is the named pilot), agree Scenarios before business rules, and keep Questions current. Green indicates RFP supplied and yellow Erie fill/confirmation; color is provenance guidance, not implementation evidence.
1. Inspect workbook Read Me, Reports & Reconciliations, and Lists. Record exact headers/order, instructions, seeded rows/IDs/notes, controlled values, and formatting.
2. Inspect report/dashboard/statement controllers and actions, view models, queries, Razor views, exports, PDF generation, and delivery mechanisms. Trace actual data sources and output paths.
3. A report/extract can be recorded when code shows it is produced or supported. Call something a reconciliation only when explicit balancing/comparison logic exists. Do not infer business purpose, audience, frequency, timing, balances, tolerance, exception process, owner or criticality from labels.
4. Cite each candidate with repository-relative paths and relevant action/model/query/view methods. Separate observed output from inferred operational use; unknowns go to Questions.

## Validation and safeguards

- Preserve workbook structure, existing report IDs/rows, formats and dropdowns. Do not treat a PDF view or generic controller scaffold as evidence of a business report without tracing it.
- Distinguish report generation from delivery, and report from reconciliation.
- Do not edit source/workbook during analysis. If explicitly requested to write, update a copy and preserve all content/formatting.

## Expected response

Return exact Reports & Reconciliations columns: Report ID; App; Repo; Report or reconciliation name; Type; Audience; Purpose; Frequency/timing; Data stores read; Source apps and systems; Balances against; Tolerance and exception handling; Output and delivery; Owner; Criticality; Notes. Include evidence and path/action per finding, unresolved Questions, and preserved seeded information.

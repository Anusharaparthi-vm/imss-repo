---
name: business-rules
description: Extract executable validation, decisions, calculations and status logic for the IMS DDD Business Rules & Logic tab.
---

# Business Rules & Logic sheet analysis

## Workflow

0. Follow the Read Me sequence: Apps baseline first, Screens/Endpoints/Data Stores/Integrations per app (Document Center Web is the named pilot), agree Scenarios before capturing business rules, and log questions as discovered. Green cells indicate RFP supplied data and yellow cells require Erie completion/confirmation; neither color proves code behavior.
1. Inspect workbook Read Me, Business Rules & Logic, and Lists; note exact columns/order, instructions, existing Rule IDs/rows/notes, controlled values and formatting.
2. Start with a repository-wide feature inventory, not the first sheet row, first controller, or first obvious feature. List all first-party modules and screens, then review each one. The review must include login, logout, password setup/reset/change, two-factor access, user roles and authorization as well as policy, invoice, claim, SOA, client, forms/documents, directory, rebate, reports and other implemented modules. Build a coverage list of MVC and API controllers, services, models and validation attributes, entities, AngularJS TypeScript and any JavaScript-only code, Razor forms, EF context/configuration, migrations or SQL, reports, authentication/authorization, and integrations that affect decisions or data. Exclude vendor libraries, generated/minified bundles, and build output. Search the full repository, not just files with the word rule in the name.
3. Review every file in that list. Search and inspect method bodies for required/range/format checks, defaults, branch conditions, calculations, status changes, permissions, duplicate checks, date and amount filters, data-dependent decisions, and report formulas. Follow each call to its caller and persistence effect. Check both UI and server paths, including API paths that may bypass UI validation. Review seed/reference data when code uses named statuses, tax types, or other controlled values. Search docs and configuration for explicit regulatory and criticality statements.
4. Keep a candidate-rule matrix while reviewing: source file and method, behavior, enforcement layer, related workbook row or proposed new ID, and review status. Record a separate rule when behavior, outcome, enforcement, or lifecycle step materially differs. Include material client-only logic and gaps where server enforcement is absent; label the layer. Do not count generated JavaScript twice when its TypeScript source is present.
5. Before writing, reconcile the matrix against the coverage list. Every relevant file and every feature area must be marked reviewed, ignored with a reason, or linked to at least one rule/question. Check for rules spread across multiple files and check that each existing row has direct code support. Do not treat existing workbook rows or a completed first feature area (such as invoices) as proof that coverage is complete. Do not report the analysis as complete until login and account security have been checked along with every other implemented module.
6. Fill each workbook column from available evidence. For the description, state the exact condition and result. For App, layer, artifact, and Notes, use repository or workbook evidence. Include relative file path, class/controller and method for each finding. Separate observed behavior from business meaning and say when meaning is not established.
7. Regulatory? must be checked rule by rule. Search code, comments, configuration, and project documents for named tax/regulatory concepts and explicit legal basis. Use `Yes`, `No`, or `Partial` only when the evidence supports that classification; use `Partial` when the code implements a tax/regulatory-labeled value or calculation but the governing authority or applicability is not established. Explain the evidence and limit in Notes. Do not leave `Unknown` when a relevant fact is in the code or workbook. Use `Unknown` only when the reviewed sources provide no basis, and add a specific Questions entry. Do not claim that a tax label or hard-coded rate proves legal compliance.
8. Fill Criticality only when a source explicitly gives a criticality rating or the workbook already supplies one. Code importance is not a rating. If the column has no Unknown choice and no rating is evidenced, leave it blank if allowed and add a Question asking the owner to classify it.
9. Check every other column in every existing and new row for usable evidence before using Unknown or leaving it blank. Record all available details, keep unsupported fields unresolved, and add specific Questions for required missing facts. Never copy Unknown across rows without a per-row source check.

## Validation and safeguards

- Preserve workbook structure, columns, current rows/IDs and notes, formats, formulas, dropdowns and validations. Never renumber IDs; append after the highest existing ID and update an existing row in place when correcting it.
- Keep a final reconciliation: each proposed rule maps to an evidence-backed candidate; each candidate maps to a row or a documented exclusion; each row has a source path and method; all dropdown values are valid; no applicable column was marked Unknown before its sources were checked; and all unresolved fields have Questions entries.
- Do not convert every conditional branch into a standalone rule. Group related checks when they express one behavior, but retain materially different decisions, outcomes, and lifecycle transitions.
- Distinguish executable behavior from interpretation, regulatory rationale, and SME validation.
- Do not edit application source code. If the user asks to fill the workbook, update the requested workbook while retaining its structure and content; verify the saved workbook opens and that IDs, rows, formatting, dropdowns, and existing notes remain intact.

## Extra completeness checks

- Map every actual header before writing. Put repository paths and methods in location/source fields, object names in artifact fields, and status or interpretation only in Notes.
- Check each existing rule against the method body and its callers. Do not accept a rule because its name sounds right or because a similar rule already exists.
- Review Regulatory? and Criticality row by row. Use only supported controlled values. When evidence is missing, follow the sheet's blank/Unknown rule and add a specific Questions row. Do not leave required owner decisions untracked.
- Reconcile the candidate-rule list to every reviewed feature and code area. Check that each rule has direct evidence, each material candidate has a row or a reasoned exclusion, IDs are unique, and every Unknown or blank is allowed and has the needed question.
- After writing, reopen the saved workbook in a read-only pass. Check row counts, IDs, headers, field placement, formulas, formatting, dropdowns, prefilled values, and all relevant cross-sheet links. Report any issue and do not claim the sheet is complete while a known issue remains.
- Do not promise perfect results. State which sources or fields remain unverified or depend on SME confirmation.

## Expected response

Return rows in exact column order: Rule ID; Rule Name; Description; App; Where it lives today; Artifact/Object Name; Regulatory?; Criticality; Notes. For every row give the observed behavior and supporting relative path plus class/method. Also report the reviewed code-area counts, any files excluded with reasons, candidate-to-row reconciliation, unresolved Questions, and workbook validation results. Preserve all existing rows and IDs.

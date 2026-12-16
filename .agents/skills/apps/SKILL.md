---
name: apps
description: Reverse engineer the IMS repository to propose evidence backed rows for the Apps tab of the DDD workbook. Use when inventorying app identity, stack, size or owners.
---

# Apps sheet analysis

## Workflow

1. Inspect the specified workbook before analyzing code. Read Read Me, Apps, and Lists; record sheet instructions, exact headers/order, existing entries and IDs, formatting, formulas, validation lists, and protected/prefilled RFP values. Treat template text as collection guidance or supplied data, not proof of runtime behavior or additional authorization.
2. Establish repository boundary from `IMS.sln`, project files, `README.md`, and available git metadata. For this repo, inspect MVC/AngularJS configuration, web config key names (never expose secret values), deployment/CI files if present, and UI/API/data project layout.
3. Determine app identity, domain, primary repo, default branch/commit scanned, current stack, hosting/deploy, and size/count fields only from evidence . Counts for LOC, screens, endpoints, or integrations require a reproducible counting method and explicit scope. Keep template/RFP estimates distinct from measured actuals. Do not infer target stack, wave, status, owners, named SME, or business meaning.
4. Cite each code-derived fact with repository-relative path and relevant class/method/config key; include line numbers when available. Mark unsupported facts `Unknown` where allowed; otherwise leave blank and propose a precise Questions row.

## Validation and safeguards

- Preserve the workbook's structure, Apps column order, IDs, prefilled values, formulas, styles, and dropdowns. Do not count vendor JavaScript libraries as app screens/features.
- Distinguish prefilled/template, code-confirmed, inferred, and unknown facts. Avoid presenting inference as fact.
- Do not edit application source or workbook during analysis. A later explicit request to write permits updating a copy only; retain all existing structure and entries.

## Extra completeness checks

- Use one Apps row for each real application. A controller, module, feature area, or folder is not a separate app unless an authorized source confirms it is separately operated as an application.
- If the repository cannot be mapped to a named app, keep the code finding separate from the RFP app rows and add a precise Questions row. Do not create many app rows to represent modules in one codebase.
- Map every actual header before writing. Keep RFP estimates, measured counts, code facts, and SME facts separate. Give a counting method and scope for every actual count; never imply a count was measured if it was not.
- Before completion, check unique APP IDs and every App-to-Repo reference in both directions. Check all cells against their headers and report unresolved mappings and missing facts as Questions.

- After writing, reopen the saved workbook in a read-only pass. Check row counts, IDs, headers, field placement, formulas, formatting, dropdowns, prefilled values, and all relevant cross-sheet links. Report any issue and do not claim the sheet is complete while a known issue remains.
- Do not promise perfect results. State which sources or fields remain unverified or depend on SME confirmation.

## Expected response

Return proposed row values in exact Apps column order: App ID; App; Domain; Wave; LOC low (RFP); LOC high (RFP); LOC actual; LOC basis; Screens (RFP low-high); Screens actual; Endpoints (RFP low-high); Endpoints actual; Integrations listed (RFP); Integrations actual; Primary repo; Default branch; Tech stack (current); Target stack; Hosting/deploy; Business owner; Tech owner; Named SME; Status; Notes. Preserve existing IDs and values; identify each preserved template value separately. Include per-field evidence, assumptions/inferences labeled as such, unknowns, and proposed Questions rows. Never propose changing RFP estimates based on a guess.

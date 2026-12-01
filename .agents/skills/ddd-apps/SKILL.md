---
name: ddd-apps
description: Reverse engineer the IMS repository to propose evidence backed rows for the Apps tab of the DDD workbook. Use when inventorying app identity, stack, size or owners.
---

# Apps sheet analysis

## Workflow

0. Follow the workbook Read Me's collection sequence: establish the Apps baseline across the listed applications first; then inventory Screens, Endpoints, Data Stores, and Integrations per app (the Read Me names Document Center Web as pilot); agree Scenarios before finalizing business rules; log unknowns in Questions throughout. Respect the Read Me color key: green entries are RFP supplied and yellow entries need Erie completion/confirmation. Colors describe template provenance/ownership, not code evidence.
1. Inspect the specified workbook before analyzing code. Read Read Me, Apps, Repos, and Lists; record sheet instructions, exact headers/order, existing entries and IDs, formatting, formulas, validation lists, and protected/prefilled RFP values. Treat template text as supplied context, not code evidence or proof that a local checkout implements a listed app.
2. Establish repository boundary from `IMS.sln`, project files, `README.md`, and available git metadata. For this repo, inspect MVC/AngularJS configuration, web config key names (never expose secret values), deployment/CI files if present, and UI/API/data project layout.
3. Determine app identity, domain, primary repo, default branch/commit scanned, current stack, hosting/deploy, and size/count fields only from evidence. Counts for LOC, screens, endpoints, or integrations require a reproducible counting method and explicit scope. Keep template/RFP estimates distinct from measured actuals. Do not infer target stack, wave, status, owners, named SME, or business meaning.
4. Cite each code-derived fact with repository-relative path and relevant class/method/config key; include line numbers when available. Mark unsupported facts `Unknown` where allowed; otherwise leave blank and propose a precise Questions row.

## Repository-to-app boundary

- Keep prefilled RFP Apps and Repos rows intact. Do not edit their names, IDs, estimates, or associations unless the user explicitly asks. In particular, do not infer that the current checkout belongs to any prefilled app or REPO ID from row order, matching labels, pilot status, domain names, or the Repos tab's prefilled app associations.
- Inventory only what the local repository proves. If the user asks to fill this repository's app facts and no prefilled app is directly mapped by repository URL/project evidence, do not force-fit the facts into one of the prefilled rows. If the workbook permits an additional row, add a clearly labeled repository-local app candidate using the next unused APP ID; state that its business-app/RFP mapping is unconfirmed. Do not add a new business app as a confirmed fact based only on a project or assembly name.
- Put per-app metrics in an app row only when code boundaries support the allocation. Aggregate repository LOC or screen counts may be recorded only in a clearly labeled repository-local candidate row, with an explicit reproducible scope and exclusions. Otherwise mark per-app actuals Unknown and add a Questions item.
- Do not populate the Primary repo field with a prefilled REPO-nn merely because that row names the app. Use a REPO ID only when repository evidence (such as the matching remote URL or documented project mapping) confirms the association; otherwise mark it Unknown and ask for the mapping.

## Validation and safeguards

- Preserve the workbook's structure, Apps column order, existing IDs, prefilled RFP values, formulas, styles, and dropdowns. Do not count vendor JavaScript libraries as app screens/features. When asked to write, update the exact workbook specified by the user; do not silently create a copy or rewrite unrelated prefilled rows.
- Distinguish prefilled/template, code-confirmed, inferred, and unknown facts. Avoid presenting inference as fact.
- Do not edit application source code. Do not edit the workbook during analysis-only requests. A later explicit write request permits updating the specified workbook while preserving all existing structure and prefilled entries.

## Expected response

Return proposed row values in exact Apps column order: App ID; App; Domain; Wave; LOC low (RFP); LOC high (RFP); LOC actual; LOC basis; Screens (RFP low-high); Screens actual; Endpoints (RFP low-high); Endpoints actual; Integrations listed (RFP); Integrations actual; Primary repo; Default branch; Tech stack (current); Target stack; Hosting/deploy; Business owner; Tech owner; Named SME; Status; Notes. Preserve all nine prefilled RFP app/repo rows unless the user explicitly authorizes edits to them. Keep any repository-local candidate separate and label its RFP mapping unconfirmed. Include per-field evidence, measurement scope, unknowns, and precise Questions rows. Never change or fill prefilled RFP estimates based on a guess.

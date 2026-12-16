---
name: screens
description: Inventory IMS Razor and AngularJS screens for the DDD Screens tab, tracing routes and endpoint callers.
---

# Screens sheet analysis

## Workflow

0. Follow the Read Me sequence: Apps baseline, then Screens/Endpoints/Data Stores/Integrations per app (Document Center Web is the named pilot), then agree Scenarios before business rules; collect Questions throughout. The template marks green as RFP supplied and yellow as Erie fill/confirmation, not as code evidence.
1. Inspect workbook Read Me, Screens, Scenarios, and Lists. Record both sheets' instructions, exact columns, existing SCR/SCN IDs, rows/notes, formats and dropdowns. Treat Screens and Scenarios as a linked pair; check both before drafting or writing either one.
2. Inventory user-facing views in `IMS.WebMvc/Views`, associated MVC controller actions, layouts/partials, AngularJS modules/controllers under `Scripts/app`, and actual navigation. Exclude vendor/framework assets under library folders.
3. Map a screen/view to an action/route and client requests/endpoints only when code traces support the link. A partial is not automatically a distinct screen; identify the user-facing view boundary conservatively.
4. State purpose only as supported by labels and behavior. User roles and scenario associations require explicit code/workbook evidence; otherwise mark unknown/unassigned and propose Questions.
5. Cite repository-relative view and controller/Angular paths plus relevant method/action names, with line numbers when available.
6. Build a crosswalk from each distinct, code-evidenced screen to the scenario(s) that use it. Screens column K must reference existing Scenario IDs in Scenarios column A; Scenarios column F must reference existing Screen IDs in Screens column A. Keep references reciprocal whenever both IDs exist. Use the template's separator for multiple IDs, or comma and space if none is specified.

## Validation and safeguards

- Preserve workbook sheet structure, column order, seeded entries/IDs, formatting and dropdowns. Do not assign colliding IDs; propose new IDs as provisional only after checking existing values.
- Distinguish view files from actual screens and prefilled metadata from code-confirmed findings.
- Never invent, renumber, or silently change SCR/SCN IDs to force a match. If a code-derived candidate has no assigned Scenario ID, leave the reciprocal Screens K association unassigned/Unknown as the template allows and add a precise Questions item. Do not add a partial/layout row solely to create a reference; a shared UI component may be listed only when independently relevant to an evidenced action and clearly labeled as a component.
- Before finishing, validate both directions: every SCR token in Scenarios F exists in Screens A, and every SCN token in Screens K exists in Scenarios A. Check duplicate IDs, stale references, unassigned links and mismatches. Resolve code-supported links; report unknown or SME-dependent relationships without guessing. Do not claim the sheets match while invalid references remain.
- When an edit assigns or changes an ID, update both sides of the crosswalk in the same workbook edit.
- Do not edit application source code. During analysis-only requests, do not change the workbook. On an explicit write request, update the exact workbook the user specified, preserving structure and existing values; do not silently substitute another workbook.

## Extra completeness checks

- Map every actual header before writing. Keep view paths in View file path, route patterns in Route or URL, endpoint IDs in Endpoints called, and scenario IDs in Scenario. Do not put status labels or generic Unknowns in evidence fields.
- Inventory account/security and other less-used details, create, edit, delete, export, and PDF views. A populated Screens tab does not prove coverage is complete.
- Distinguish the MVC route that opens a screen from API calls made by that screen. Map each endpoint only when a caller or action proves the link.
- Validate Scenario links in both directions and Screen/Endpoint links in both directions. Check that IDs exist and each relationship is supported by code. List mismatches and leave the crosswalk open until they are resolved.
- After writing, reopen the saved workbook in a read-only pass. Check row counts, IDs, headers, field placement, formulas, formatting, dropdowns, prefilled values, and all relevant cross-sheet links. Report any issue and do not claim the sheet is complete while a known issue remains.
- Do not promise perfect results. State which sources or fields remain unverified or depend on SME confirmation.

## Expected response

Return rows in exact Screens column order: SCR ID; App; Repo; Screen/view name; Route or URL; View file path; Type; Purpose; User role; Endpoints called; Scenario; Notes. Include evidence links (repo-relative paths and methods), route/caller trace, unknown fields, and Questions rows. Preserve existing IDs and entries. Summarize the crosswalk check: linked rows, unassigned/unknown rows, and unresolved or invalid SCR/SCN references.

---
name: repos
description: Inventory repositories and project/build metadata for the IMS DDD workbook Repos tab with code evidence.
---

# Repos sheet analysis

## Workflow

0. Follow the Read Me sequence unless the user narrows the task to a specific local repository. A workbook's named pilot or prefilled app/repo rows are not proof that this checkout implements them. Maintain Questions throughout. Green means RFP supplied and yellow means Erie fill/confirmation; neither is code evidence.
1. Inspect workbook Read Me, Repos, Apps, Screens, and Lists. Capture headers, instructions, existing IDs/values, cross-sheet REPO references, dropdowns and formatting. Identify which rows are prefilled and keep that provenance separate from repository facts.
2. Inspect repository metadata, solution/project files and actual build/CI definitions. Record URL, branch, scanned commit/tag, monorepo status, and build pipeline only when repository files or metadata explicitly establish them.
3. Inventory app(s) using the repo, language/framework, and solution/project paths from evidence. Do not assume shared use by other apps from a workbook row alone. If the local repo cannot be tied to a prefilled app, record it as a repository-local candidate and leave the business-app mapping unknown. Do not infer Erie owner team, access requested/granted, or access status.
4. Cite paths and relevant project/config names for all code-derived facts. Identify unavailable facts as `Unknown` when allowed, or propose a Questions entry.

## Validation and safeguards

- Preserve sheet structure, column order, existing rows/values, formats, and validations. A checked-out local repository does not establish its remote URL, default branch, or deployment pipeline unless observed.
- When the user explicitly asks to remove unrelated prefilled repository rows, compare each row with repository URL/project evidence. Remove only entries that are not supported as this repo; preserve headers, styles, validations, and related rows. Do not treat a matching app label or row order as proof of a match. Allocate the next unused REPO ID only after checking all workbook IDs; do not reuse or renumber IDs that are still referenced.
- After adding/removing a repo row, reconcile references in Apps primary repo, Screens, Endpoints (including downstream repo references), Data Stores, Reports, and Integrations. Update only references to the affected repo and ensure every referenced REPO ID exists in Repos. Leave unrelated rows and sheets unchanged.
- On an explicit write request, update the exact workbook specified by the user; do not silently create a copy. Do not edit application source code. If user-directed removal would discard row content, summarize which unsupported entries will be removed in the workbook Notes or final response.
- Separate workbook prefill from repository-confirmed facts. Do not expose credentials or secrets.
- Do not edit workbook during analysis-only requests. Preserve all existing workbook content unless the user explicitly asks to remove unrelated prefilled rows.

## Extra completeness checks

- Map every actual header before writing. Do not put a status or source note in the Repo URL, branch, commit, pipeline, or owner field.
- Verify the remote URL against repository metadata without showing any credentials embedded in it. Record the checked-out branch separately from the remote default branch; do not assume they match.
- Confirm each project path and build/CI claim from files in the checkout. A `.github` folder alone does not prove a CI pipeline; inspect for actual workflow definitions.
- List only confirmed apps in App(s) using it. Treat feature folders/controllers as modules unless a source confirms separate applications. If mapping is unresolved, describe the repo locally and add a question.
- Check unique REPO IDs and App/Repo references in both directions across Apps, Screens, Endpoints, Data Stores, Reports, and Integrations. Report missing or unsupported links.
- After writing, reopen the saved workbook in a read-only pass. Check row counts, IDs, headers, field placement, formulas, formatting, dropdowns, prefilled values, and all relevant cross-sheet links. Report any issue and do not claim the sheet is complete while a known issue remains.
- Do not promise perfect results. State which sources or fields remain unverified or depend on SME confirmation.

## Expected response

Return values in exact Repos column order: REPO ID; App(s) using it; Repo URL; Default branch; Commit/tag scanned; Monorepo?; Language/framework; Solution/project paths; Build and CI pipeline; Owner team; Access requested; Access granted; Access status; Notes. Include evidence by field, unknowns, and candidate Questions rows. Distinguish supplied entries from confirmed facts, report any removed unrelated prefilled entries when user requested their removal, and verify all workbook REPO references resolve to an existing ID.

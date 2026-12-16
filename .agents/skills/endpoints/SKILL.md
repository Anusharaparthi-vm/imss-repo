---
name: endpoints
description: Reverse engineer MVC and Web API endpoint routes, methods, authorization, callers, data stores and integrations for the DDD Endpoints tab.
---

# Endpoints sheet analysis

## Workflow

0. Follow the Read Me sequence: Apps baseline first; then Screens, Endpoints, Data Stores, and Integrations per app (Document Center Web is the named pilot); agree Scenarios before business rules and keep Questions current. Green means RFP supplied and yellow means Erie fills/confirms per the template; colors are not code evidence.
1. Inspect workbook Read Me, Endpoints, and Lists; note exact columns/order, endpoint instructions, existing rows/IDs, controlled values and formatting.
2. Inventory MVC actions and Web API actions. Inspect controller attributes, base classes, action signatures/bodies, authorization attributes, filters, `RouteConfig.cs`, and `WebApiConfig.cs`.
3. Derive verb and route from explicit route/verb attributes, conventional route configuration, action name/signature and caller code. Account for overloads; identify ambiguous routes instead of guessing. Do not assume REST semantics based on method names.
4. Trace action inputs/outputs, authorization, repositories/data stores, external client calls, AngularJS/Razor callers, and other consumers. Only record read/write, store, integration, auth or consumer details when code supports them.
5. Cite each endpoint with repository-relative controller/action path and supporting config/caller/data methods; include line numbers when available. Unknown route details or consumers go to Questions.

## Validation and safeguards

- Preserve workbook structure, columns, prefilled rows and EP IDs, formatting and dropdowns. Do not generate duplicate endpoint rows for one route without explaining verb/route distinction.
- Distinguish conventional route patterns from exact concrete URLs and code evidence from guesses.
- Do not modify application source or workbook during analysis. On explicit request, update a copy and preserve all entries/formatting.

## Extra completeness checks

- Map every actual header before writing. Keep route, HTTP method, controller action, code path, purpose, auth, caller, and downstream references in their own columns.
- Use one row per callable action and method/route combination. Do not combine several actions or controllers into one route-family row. Include exposed scaffolded or empty actions and label them stubbed/empty; exclude only actions that are not routes, with a reason.
- Check authorization at the action, controller, base class, filters, and global Web/API configuration. Distinguish anonymous access, an explicit role/policy, and Unknown. Do not use Unknown when the source proves that no authorization rule is applied.
- Reconcile the full controller/action inventory with the Endpoints rows. Check each verb and route against attributes, routing config, and callers. Check Screen J against Endpoint N in both directions. An existing ID alone does not prove a correct caller link.
- Before completion, check unique EP IDs, all Repo/INT/DS/SCR references, full action coverage, and reciprocal Screen/Endpoint links. List mismatches by sheet, cell, and ID; do not claim completion while known mismatches remain.
- After writing, reopen the saved workbook in a read-only pass. Check row counts, IDs, headers, field placement, formulas, formatting, dropdowns, prefilled values, and all relevant cross-sheet links. Report any issue and do not claim the sheet is complete while a known issue remains.
- Do not promise perfect results. State which sources or fields remain unverified or depend on SME confirmation.

## Expected response

Return proposed rows in exact Endpoints column order: EP ID; App; Repo; HTTP method; Route; Controller/handler; Code anchor; Purpose; Read/Write; Integrations called; Repos called downstream; Data stores touched; Auth; Called by screens; Other consumers; Notes. Provide evidence per material field, route derivation, unknowns, and candidate Questions. Preserve seeded IDs/content.

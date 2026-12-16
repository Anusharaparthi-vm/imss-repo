---
name: data-stores
description: Trace EF contexts, entities, repositories, migrations and other persistence references for the DDD Data Stores tab.
---

# Data Stores sheet analysis

## Workflow

0. Follow the Read Me sequence: Apps baseline first, then Screens/Endpoints/Data Stores/Integrations per app (Document Center Web is the named pilot); agree Scenarios before business rules; record Questions throughout. The color key says green is RFP supplied and yellow is Erie fill/confirmation; it does not establish code facts.
1. Inspect workbook Read Me, Data Stores, and Lists. Record exact columns/order, instructions, existing DS IDs/rows/notes, validations, and formatting.
2. Trace EF contexts and `DbSet`s, entity configurations, repositories, migrations, connection-string names, and actual controller/service access paths. Search for raw SQL, stored procedures, files, caches, queues, and other persistence references.
3. Identify logical entity/schema areas, configured technology, readers and writers only as demonstrated. A provider/config key does not establish deployed database name/topology. Separate identity/auth persistence from business persistence only if code supports the distinction.
4. Cite each claim with path and relevant context/configuration/repository/caller method. Never reveal credentials or secret values. Unknown owner/team, shared status, classification, or production topology must remain unknown and become a Questions item.

## Validation and safeguards

- Preserve workbook structure, columns, prefilled DS IDs/rows, formats and dropdowns. Use controlled Type values when supported; do not infer SQL Server, Redis, S3, or another technology without evidence.
- Distinguish read vs write from actual call paths; entity existence alone does not establish which app reads/writes it.
- Do not edit workbook or application source during analysis. If explicitly requested, update a copy and retain existing structure/content.

## Extra completeness checks

- Map every actual header before writing. Do not put a status, generic Unknown, or integration ID in a field that asks for a file path, owner, reader, writer, type, or data class.
- Trace every configured connection string to its context/client and call paths. Separate active settings from unused or fallback settings. Do not call a fallback active when the configured connection is used.
- Check App and Repo names against confirmed mappings. Do not list code modules as separate apps unless that is confirmed.
- Review Owner, Written by, Read by, Shared with other apps, and Data class separately. Search for evidence for each and add Questions for material unknowns.
- Check unique DS IDs and every Repo, Endpoint, Report, and Integration reference to a store. Verify the meaning of each relationship, not only that the ID exists.
- After writing, reopen the saved workbook in a read-only pass. Check row counts, IDs, headers, field placement, formulas, formatting, dropdowns, prefilled values, and all relevant cross-sheet links. Report any issue and do not claim the sheet is complete while a known issue remains.
- Do not promise perfect results. State which sources or fields remain unverified or depend on SME confirmation.

## Expected response

Return exact Data Stores column order: DS ID; App; Repo; Name; Type; Schema/tables used; Owner today; Written by; Read by; Shared with other apps; Data class; Notes. Include evidence paths/methods per field, unknowns, and proposed Questions; preserve IDs and existing information.

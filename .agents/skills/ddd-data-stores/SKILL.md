---
name: ddd-data-stores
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

## Expected response

Return exact Data Stores column order: DS ID; App; Repo; Name; Type; Schema/tables used; Owner today; Written by; Read by; Shared with other apps; Data class; Notes. Include evidence paths/methods per field, unknowns, and proposed Questions; preserve IDs and existing information.

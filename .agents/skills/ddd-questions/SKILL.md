---
name: ddd-questions
description: Convert unresolved code and template data gaps into precise, nonduplicative Questions tab entries for DDD discovery.
---

# Questions sheet analysis

## Workflow

0. Follow the Read Me sequence: Apps baseline; Screens/Endpoints/Data Stores/Integrations per app (Document Center Web is the named pilot); agree Scenarios before business rules. Maintain Questions throughout. Respect the color key (green RFP supplied; yellow Erie fill/confirmation) as provenance guidance only.
1. Inspect workbook Read Me, Questions, and Lists. Capture exact columns/order, instructions, all seeded IDs/questions/gaps, answers, owners and statuses.
2. Compare current code findings and workbook requirements to identify material unknowns requiring Erie/SME confirmation. State the inspected code boundary. Absence from inspected code is not proof that a feature/integration/data store does not exist.
3. Search existing rows for duplicates. For each proposed addition, state the precise unknown, why code/template cannot resolve it, who should answer only if known, and what decision/analysis it blocks when supported.
4. Cite evidence for the gap or conflict using file paths/methods or the relevant workbook source. Preserve existing questions, answers, IDs and statuses; do not fill them without evidence.

## Validation and safeguards

- Do not invent answers, owners, due dates, response dates, or status. Use the sheet's allowed status vocabulary only when evidenced; leave unknown fields blank.
- Distinguish a code gap from an affirmative finding of absence. Preserve seeded RFP data gaps and do not duplicate them.
- Do not modify workbook or application source during analysis. An explicit write request applies to a copy and must preserve existing data/formatting.

## Expected response

Return only proposed rows in exact Questions column order: Q ID; App; Question/gap; Ask of Erie; Owner; Due; Status; Answer; Answered on. Do not assign colliding IDs; mark a suggested new ID provisional. Include evidence and rationale for each addition, and separately list existing questions left unchanged.

---
name: ddd-integrations
description: Find and trace actual outbound, inbound and infrastructure integrations in IMS for the DDD Integrations tab.
---

# Integrations sheet analysis

## Workflow

0. Follow the Read Me sequence: Apps baseline first, then Screens/Endpoints/Data Stores/Integrations per app (Document Center Web is the named pilot); agree Scenarios before business rules and add Questions continuously. Green means RFP supplied and yellow Erie fills/confirms; neither color proves a code integration.
1. Inspect workbook Read Me, Integrations, and Lists. Capture exact column order, instructions, all prefilled RFP rows/INT IDs, trace status, categories, controlled vocabularies and formatting.
2. Search application code/configuration for outbound HTTP/SOAP clients, service references, SMTP/email, identity providers, file transfer/storage SDKs, brokers/queues, caches, and inbound APIs. Trace actual client call sites, methods/operations, configuration keys, payload contracts, direction, protocol and failure behavior.
3. Keep RFP/template integration listings distinct from implementation evidence. An RFP row is not proof the integration exists in code. Do not infer external system, owner, volume/frequency, delivery guarantee, auth, topic/queue, sync/async, or failure behavior without evidence.
4. Cite implementation with repository-relative path, class/method and config key; never include secret values. Use the sheet's dropdown vocabulary when evidence supports a choice; otherwise use Unknown/Not started/Not found in code only where appropriate and permitted, or raise a question.

## Validation and safeguards

- Preserve workbook structure, all seeded RFP entries and IDs, values, formats and validations. Keep source attribution (RFP/code/SME) accurate and separate.
- Distinguish inbound API exposure from a proven external consumer. Do not claim contract/schema, guarantee, or operating behavior absent code evidence.
- Do not edit app source or workbook during analysis. If explicitly requested, update a copy preserving all prefilled information.

## Expected response

Return exact Integrations column order: INT ID; App; Repo; Integration (RFP name); Category; External system; Owning team; Protocol; Direction; Operations used; Client class and config key; Linked infrastructure/business INT; Sync/async; Interaction style; Broker/topic/queue/cache key; Message or payload contract; Delivery guarantee; Frequency/volume; Failure behaviour; Auth; Trace status; Source; Notes. For every material field include evidence or mark Unknown; include Questions and preserve seeded RFP details/IDs.

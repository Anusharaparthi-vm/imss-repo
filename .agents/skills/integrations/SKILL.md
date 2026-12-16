---
name: integrations
description: Find and trace actual outbound, inbound and infrastructure integrations in IMS for the DDD Integrations tab.
---

# Integrations sheet analysis

## Workflow

0. Follow the Read Me sequence: Apps baseline first, then Screens/Endpoints/Data Stores/Integrations per app (Document Center Web is the named pilot); agree Scenarios before business rules and add Questions continuously. Green means RFP supplied and yellow Erie fills/confirms; neither color proves a code integration.
1. Inspect workbook Read Me, Integrations, and Lists. Capture exact column order, instructions, all prefilled RFP rows/INT IDs, trace status, categories, controlled vocabularies and formatting.
2. Search first-party source and active configuration for each integration type in the checklist below. Trace each candidate to a use site and record its class, method, configuration key, direction, protocol, payload, and failure behavior when the code proves them. Use project/package references and comments only as leads; they do not prove a working integration.
3. Check both application callers and exposed routes. Trace AngularJS/TypeScript/JavaScript HTTP calls to their destination. Record inbound API exposure without naming an external consumer unless a caller or deployment record identifies it.
4. Trace every configured connection string to its context or client. Record each active database connection as an infrastructure integration and link it to its Data Stores ID. Do not list unused connection strings or fallback values as active integrations. Keep local file storage in Data Stores; list it here only when code transfers files to or from another system.
5. Keep RFP/template rows separate from implementation evidence. Never infer the external system, owner, volume/frequency, guarantee, authentication, queue/topic, sync/async behavior, or failure handling without evidence. Mark each candidate as active in code, configured but deployment unconfirmed, stubbed, commented out, or not found, as applicable.
6. Cite each code finding with repository-relative paths and classes/methods. Include the configuration key when there is one. Never copy secret values into the workbook. Use the sheet's controlled values when supported; otherwise use Unknown or add a precise Questions item.

## Completeness sweep

Search the application code, configuration, and project files. Exclude vendor libraries, minified files, maps, generated output, and binaries from keyword results; inspect first-party browser code separately. Search for these groups, then follow every match to a real call site:

- HTTP clients and service references: `HttpClient`, `WebClient`, `HttpWebRequest`, REST/SOAP/gRPC clients, generated service references, and browser `$http`, `$resource`, `fetch`, `XMLHttpRequest`, or AJAX calls.
- Email and messaging: `SmtpClient`, `MailMessage`, email SDKs, SMS/telephony clients, brokers, queues, event buses, and publish/subscribe code.
- Authentication and identity: active OAuth, OIDC, SAML, federation, external login providers, and identity SDKs. Separate active registration from commented examples and local cookie authentication.
- Data and storage: all connection strings and their context/client use, cloud storage or file-transfer SDKs, caches, and local filesystem paths. Cross-check active databases against Data Stores IDs.
- Operations and telemetry: Application Insights or other telemetry/logging exporters and monitoring SDKs. A package reference alone is not enough; verify configuration and registration.
- Other external boundaries found in code or configuration, such as payment, address, document, or map services.

Before writing, reconcile search results against the Integrations sheet and Questions sheet. Preserve all seeded RFP IDs and rows. Give each distinct active connection/provider one stable INT ID; combine multiple client classes only when they call the same evidenced external system. Do not turn a stub, commented provider, unused setting, local library, or internal file path into a live external integration. Record material gaps as Questions rather than guessing.

## Validation and safeguards

- Preserve workbook structure, all seeded RFP entries and IDs, values, formats and validations. Keep source attribution (RFP/code/SME) accurate and separate.
- Distinguish inbound API exposure from a proven external consumer. Do not claim contract/schema, guarantee, or operating behavior absent code evidence.
- Cross-check database integrations against the Data Stores sheet and use the matching DS ID in Notes; do not treat a connection string as proof of the production database host.
- Report the outcomes of the full search, including important candidates ruled out because they are stubs, comments, unused configuration, or local-only code.
- Do not edit app source or workbook during analysis. If explicitly requested, update a copy preserving all prefilled information.

## Extra completeness checks

- Map every actual header before writing. Trace status must contain a valid trace state; Source must contain the real RFP, code, or SME source; Notes must contain explanation. Never put `Chain complete` in Source or a file path in Trace status.
- Give one stable INT ID to each distinct provider/connection used by a confirmed app. Do not make duplicate rows for the same provider just because several modules call it. Keep distinct operations and app links clear where the workbook allows them.
- Keep RFP rows separate from code findings. Do not call an RFP item implemented because its row exists. Mark stubs, commented examples, unused settings, and deployment-unconfirmed services accurately.
- Check auth, failure behavior, protocol, direction, payload, sync/async, and delivery claims against code/configuration. Do not infer a guarantee or live deployment from a package or setting alone.
- Never print, copy, or save secret values. If source contains a hard-coded credential, say only that a credential is present, do not repeat it, and flag the source path for secure handling.
- Check unique INT IDs and every Endpoint, Repo, and Data Store reference. Verify each cell against its header and report incorrect or incomplete links.
- After writing, reopen the saved workbook in a read-only pass. Check row counts, IDs, headers, field placement, formulas, formatting, dropdowns, prefilled values, and all relevant cross-sheet links. Report any issue and do not claim the sheet is complete while a known issue remains.
- Do not promise perfect results. State which sources or fields remain unverified or depend on SME confirmation.

## Expected response

Return exact Integrations column order: INT ID; App; Repo; Integration (RFP name); Category; External system; Owning team; Protocol; Direction; Operations used; Client class and config key; Linked infrastructure/business INT; Sync/async; Interaction style; Broker/topic/queue/cache key; Message or payload contract; Delivery guarantee; Frequency/volume; Failure behaviour; Auth; Trace status; Source; Notes. For every material field include evidence or mark Unknown; include Questions and preserve seeded RFP details/IDs.

# Neuradix Atlas — architecture and product boundaries

Busuttil Technologies Limited · 31 December 2026 · Architecture revision 0.9

Status: target architecture and implementation requirements. This document replaces the initial independent-platform brief with an evolution of existing Atlas. No application changes or new acceptance results are claimed. The original filename is retained; the revision in this header identifies the design version.

Companion: `Neuradix_Atlas_Evolution_Implementation_Plan.md`, plan revision 1.7. The earlier architecture review remains a dated assessment of the inspected code. The canonical product documents are maintained in `KevinBusuttil/neuradix.atlas.solo.flutter`; Team carries an identical versioned copy.

Revision 0.4 defines the commercial product boundary: a shared Atlas core, configurable capabilities, reusable migration adapters and customer deployment profiles. Customer migration dates, mappings, pilots and handover plans are maintained in separate customer documents. This architecture retains the reusable import and continuity requirements. All new capabilities remain proposed until implemented and verified.

Revision 0.5 retains the internal stock transaction model and specifies familiar accounting language, simple business actions and explicit sales/purchase return rules. It also preserves mixed sales orders containing positive sale lines and negative return lines. Sections 2.1–2.2, 6.2–6.3 and 7.1 define the presentation, posting and reconciliation requirements; this revision makes no claim that those changes are implemented.

Revision 0.6 makes stock closing adjustments visible in the ordinary stock ledger, with before-and-after values and traceable links to original transactions, cost sources and GL entries. Section 7.2 defines the posting, comparison and historical-reporting contract. These remain implementation requirements; no application change or completed closing test is claimed.

Revision 0.7 makes independent use by a business owner without finance knowledge a mandatory Solo product requirement. Section 2.3 defines owner-facing journeys, accountant handover and the usability acceptance boundary. This specifies intended behaviour; it does not claim an implemented UI change, repository consolidation or completed user testing.

Revision 0.8 adopts the owner's two edition repositories, each containing one complete Flutter app with Core and Hub integrated as internal source. Section 2.4 defines the distinct interfaces and shared maintenance contract. `CONSOLIDATION_STATUS.md` records actual implementation and validation. The wider Rust, accounting and owner-usability targets retain their own acceptance gates.

Revision 0.9 records Team as the current delivery priority. Section 2.5 separates Team delivery gates from deferred Solo work while retaining both editions' product guarantees.

## 1. Product commitments

**Neuradix Atlas is being developed as a commercial ERP product for multiple independent customer organisations.** Its architecture and roadmap serve a repeatable, supported product, with configuration and extensions for different business needs. Customer projects supply requirements and validation evidence; they do not define the identity or full scope of Atlas.

Evolve the existing Atlas product into an independent Rust-based ERP foundation with Frappe-style metadata and robust transaction relationships informed by established ERP designs. Preserve existing functionality and the current Flutter investment. Neither an AX installation nor a relationship with a particular customer is required to adopt Atlas.

**Atlas Solo remains a simple, standalone application for a small business whose books are managed by one operator. It remains fully usable offline for its core business operations. Atlas Team adds shared working and central authority; advanced operational processes are optional.**

**Solo's primary user is a business-minded person with no assumed finance or bookkeeping knowledge who leaves accounting work to an accountant. That person must understand and operate Solo independently. Requiring a finance person to explain, configure or perform ordinary supported work is a product usability failure.**

These are requirements for every phase:

1. Solo installs and operates as an ordinary local application. Core operation needs no backend, container, locally administered service, mandatory cloud account or online licence validation.
2. Solo can cold-start without a network and create, post, reverse and report on its supported transactions. Installed metadata, business rules and required reference data are local. Local printing/PDF creation, export, backup and restore remain available offline, subject to the selected device and local peripheral support.
3. Optional external services naturally require connectivity: sending email, online payments, remote synchronisation and hosted AI are examples. Their unavailability must not prevent local bookkeeping, reporting or recovery. A local save and an external delivery have separate statuses.
4. Existing working features stay available in their existing editions. This evolution does not move Solo features into Team, remove modules, force a new costing method or reduce supported currencies. Preserve existing custom fields, layouts, templates, imports, reports and exports.
5. The simple experience remains the default. Do not introduce extra obligatory screens, compulsory orders before invoices, warehouse stages, posting-profile setup or approvals into existing simple workflows.
6. Existing documents, balances, numbering, links and historical reports survive migration. Never silently rerun new accounting logic over previously posted history.
7. Solo retains local data ownership and a usable local recovery path. Team retains central posting authority and its separately defined offline POS confirmation behaviour.
8. Users work with goods receipts, deliveries, invoices, credit notes, cost adjustments and payments. Internal stock stages must not require them to learn “physical versus financial posting”. Simple and advanced workflows enforce the same return, costing and accounting guarantees, including mixed sale/return orders.
9. Solo's standard setup, daily work, corrections and accountant-report preparation require no finance training. Its screens ask for understandable business facts; the system derives the accounting effects. Section 2.3 governs this requirement across every implementation phase.

“Preserve functionality” requires a baseline inventory. A feature name or UI button alone does not establish that a workflow is currently complete. Record each existing capability as working, limited, unfinished or not applicable; preserve working behaviour and track existing gaps explicitly.

Migration is an optional product adoption capability. Source-system adapters, including a planned AX adapter, use the same canonical import contract when implemented and qualified. Customer source mappings and opening dates are configuration. Historical imports appear in ordinary Atlas documents and reports while retaining their source identity. Migration must not add a service dependency or mandatory ERP stages to normal Solo operation. A new customer can also start a fresh book without a legacy system.

### 1.1 Commercial product, adapters and deployment profiles

| Scope | Responsibility and boundary |
| --- | --- |
| Shared Atlas product | Accounting, stock, costing, documents, reporting, metadata, permissions, upgrade/recovery and supported Solo/Team operation; use domain concepts independent of any customer's name or source database |
| Optional product capabilities | Reusable workflows such as advanced fulfilment, reservations, tracking dimensions and cost allocation, enabled through documented profiles and permissions |
| Source-system adapters | Extract and map AX or another explicitly supported source into the canonical Atlas import model; source-specific table/status knowledge stays outside the core financial engine |
| Customer deployment profiles/extensions | Account and dimension mappings, dates, rules, templates and integrations selected for an installation; keep any exceptional customer behaviour in a versioned extension rather than a fork of the core product |
| Validation datasets and pilots | Representative synthetic books and authorised customer data used to prove declared behaviour; passing one customer's pilot is evidence for its tested scope, not the definition of commercial product readiness |

A customer-derived request enters the core when it expresses a reusable domain need. A broadly useful variation becomes a configurable capability; a genuinely individual rule belongs in an extension or deployment profile. Core commands and schemas must not branch on a named customer, source database, account code or customer opening date. Avoid a general plugin-runtime rewrite merely to enforce this boundary; use the existing metadata and explicit extension contracts.

Customer projects validate declared product capabilities with their own data and acceptance records. Their source scope, dates, customisation mappings and execution packages belong in their deployment plans. Retain supplied-source attribution in those records; use neutral domain names and synthetic or authorised anonymised examples in general product documentation and fixtures.

Commercial delivery requires repeatable installation/onboarding, supported configuration, upgrades, backup/recovery, documentation and support diagnostics for independent customers. Prove the same product build with multiple independent book profiles, including a fresh book without a source adapter or customer migration configuration. Synthetic profiles are sufficient for this portability check; it does not require recruiting another live customer before continuing engineering. Each customer's data, mappings and extensions must remain scoped to its own installation/tenant/book as applicable. Existing local-first and offline commitments continue to govern commercial licensing and distribution choices.

## 2. Editions and process complexity are separate

| Concern | Solo | Team |
| --- | --- | --- |
| Operating model | One operator maintains a local book | Multiple authorised users share authoritative books |
| User interface, target | Dedicated owner-facing journeys in Flutter, with plain language and guided actions | Role-specific Flutter workspaces, including detailed accountant/CFO views |
| Primary audience | Business owner without assumed finance knowledge; accountant receives reports | Business operators, managers, accountants and CFOs, with detail appropriate to each role |
| Authoritative storage | Local SQLite | PostgreSQL on the Team server |
| Business rules, target | Embedded Rust library, adopted incrementally | Shared Rust library hosted by the server |
| Offline operation | Full supported local workflows | Local drafts/cache; official financial posting follows the Team authority contract |
| Additional processes | Existing capabilities remain accessible when enabled | Additional processes enabled as required, alongside existing capabilities |
| Setup | Business questions and sensible defaults | The same basic setup plus members, roles and server connection |
| Recovery | Local backup and restore without contacting a server | Server backup/recovery plus documented client resynchronisation |

A simple Team installation may serve a shop with two users and the same sale/payment workflow as Solo. Complexity follows business needs, not the number of users.

Use versioned capability and workflow profiles. A service business may show customers, invoices, expenses, payments and reports. A retailer may add stock and POS. A distributor may enable partial deliveries, reservations and purchase-receipt matching. Existing specialised tools remain discoverable rather than being silently disabled by a new default profile.

Profiles configure screens, defaults and applicable processes. They are distinct from access permissions and commercial entitlements. In Team, the server enforces permissions and posting rules even if a client hides a feature. In Solo, equivalent applicable rules execute locally. Changing a profile never changes previously posted facts; disabling a capability leaves its historical records readable.

A simple sale may create the invoice, stock and payment effects through one guided action. It need not create an order or separate dispatch document. An advanced workflow can use separate stages with explicit links. Both follow the same accounting invariants.

### 2.1 Accounting language and independent progress

Retain origins, quantity events, value entries, allocations and effective dates internally. Engineering documentation and compatible APIs may retain precise technical names; changing screen labels is not permission to rename persisted fields or reinterpret history. Default screens, prompts, reports and help use the following vocabulary.

| Internal concern | User-facing wording and meaning |
| --- | --- |
| Physical receipt or issue | Goods received, Goods delivered, Customer return received or Goods returned to supplier, with quantity, location and date |
| Invoice recognition | Supplier invoice posted or Sales invoice posted; posting an invoice is distinct from moving goods and paying money |
| Provisional receipt value | Receipt value; label the cost as estimated when applicable and explain that the supplier invoice or additional charges may change it |
| Invoice-derived purchase value | Invoiced purchase cost; do not call it final cost, because attributable charges and corrections can follow |
| Value-only event or cost allocation | Cost adjustment, Additional landed cost or Cost-of-sales adjustment, with source, amount and posting date |
| Receipt accrual or unmatched billing | Goods received not invoiced, Supplier invoices awaiting goods, or the appropriate customer delivery/invoice equivalent |
| Party settlement | Payment allocated, Credit applied or Refund recorded; do not use the same label as an inventory cost adjustment |

A receipt can already post inventory and an accrued liability under the configured perpetual accounting policy. Therefore “financial” must not imply that earlier goods movements had no accounting effect. This terminology change does not switch existing books to periodic accounting or adopt another ERP's posting policy.

Show independent receipt/delivery, billing/credit and payment progress, including partial quantities. For example, “100 received · 60 billed · 40 awaiting invoice”; an invoice may also precede the goods. Returns have their own progress, such as “2 returned · credit pending”. Keep gross original, returned, invoiced and credited quantities available rather than overwriting the original transaction. Show receipt/delivery date, invoice date and accounting posting date by those names when relevant. “Billed”, “paid” and “cost adjusted” are separate facts.

### 2.2 Simple actions, including returns

Preserve short direct-sale and direct-purchase journeys. When goods and the invoice are recorded together, one confirmation may post both effects atomically. When goods were recorded earlier, link the invoice to that movement and do not move them again. Optional warehouse stages remain optional; the internal relationships are required even when several effects share one screen.

Start a return from the original invoice, delivery, receipt or a negative sales-order line where available. Prefill source lines and remaining eligible quantities. A dedicated return form may accept a positive “Quantity to return”; a normal sales-order grid must continue to accept negative return quantities alongside positive sale quantities. Interpret direction consistently without requiring users to enter negative ledger amounts.

The guided action makes only the relevant business choices visible: which goods, how many, where they are going, whether goods actually move now, whether a credit is issued/recorded now or later, and whether the resulting credit is retained, applied or refunded. Use “Receive returned goods”, “Return goods to supplier”, “Issue customer credit note”, “Record supplier credit note”, “Apply credit” and “Record refund”. Localisation may call a purchase-side document a debit note; preserve its accounting meaning and source document identity.

An existing return movement is selected as “Goods already returned”; a later credit must reuse it. A price-only credit explicitly says “No goods returned”. Do not expose a loosely coupled “Update Stock” switch whose accidental combination with another return can duplicate movement. Show the planned quantity, credit and cash effects before posting. Additional authorisations apply only where the configured business policy requires them; a formal return authorisation document is not mandatory for simple flows.

A combined goods-return and credit operation commits its local documents, stock/value effects, party/tax entries and allocations together. Separate-day actions commit independently and display pending work. A bank/payment-provider refund is a separately tracked external operation with durable retry and confirmation; failure must not undo goods already received or pretend the refund succeeded. Team returns retain the existing posting authority and offline POS boundaries; this document does not introduce new offline refund authority.

### 2.3 Solo: independent use without finance knowledge

Design Solo around the owner's business tasks: create an invoice, record money received, enter a bill or expense, record a payment, check stock where relevant, correct a mistake and prepare information for the accountant. Use separate Solo navigation and guided journeys wherever sharing a Team screen would burden the owner. Shared calculation rules and data contracts do not require identical screens.

The following are release requirements:

- **Understandable setup and defaults.** Standard setup asks about the business, its products/services and applicable factual details in everyday language. Supply supported accounting defaults internally. Creating a chart of accounts, selecting debit/credit accounts, configuring posting profiles or understanding a costing method cannot be prerequisites for ordinary supported use.
- **Business actions and explanations.** Labels, required fields, status messages, previews, help and errors must be understandable without finance training. Prefer actions such as “Create invoice”, “Record payment”, “Add expense”, “Who owes me?” and “Bills to pay”. Explain any necessary financial term at the point of use. Renaming a complex accounting form alone does not satisfy this requirement.
- **Automatic accounting with guided corrections.** Derive ledger entries, tax and stock effects from business actions under the supported configuration. Guide the owner through correcting an invoice, recording a return or refund and resolving a missing detail. Ordinary corrections must not require manual journals or interpreting account codes. Preserve posted history and the existing reversal, credit and payment controls.
- **Accurate, understandable summaries.** Distinguish sales from money received, bills from payments, and profit from available cash. State report periods and relevant tax inclusion clearly. Simplicity does not permit misleading totals or weakened accounting guarantees. Keep advanced tools and existing capabilities accessible through optional detail or accountant workspaces without making them required owner steps.
- **Straightforward accountant handover.** Provide a clear “Prepare reports for my accountant” action with a date range and a locally generated package. Include sales/invoice detail, credits, purchases/expenses, receipts/payments, outstanding customer and supplier balances, and relevant tax summaries and supporting-document references for the supported scope. Provide human-readable reports and structured exports with enough identity and totals for reconciliation. The owner need not understand journals, trial balances or export account mappings to prepare it. Creating the package works offline; sending it electronically is a separate optional delivery action.

An accountant may review reports, perform specialist accounting work or advise the business; their participation is not a dependency for operating Solo. Validate the owner experience with representative people without finance training completing the supported setup, daily-work, correction and handover tasks unaided, using only in-app guidance. Record confusion and assistance requests. Independently validate the resulting records and exports with an accountant. Both usability and accounting correctness must pass; a developer or accountant demonstrating the app does not establish owner usability.

Team retains accessible language alongside proper financial terminology and detailed accountant/CFO tools. Its operational users receive role-appropriate workspaces. Solo's usability requirements do not remove existing capabilities or change posting authority, offline guarantees or the economic meaning of transactions.

### 2.4 Integrated applications and separate edition repositories

| Repository | Responsibility |
| --- | --- |
| `KevinBusuttil/neuradix.atlas.solo.flutter` | Complete Solo app, local operation, plain-language owner journeys and accountant handover; canonical shared architecture and plan |
| `KevinBusuttil/neuradix.atlas.team.flutter` | Complete Team app, operational workspaces and accountant/CFO interfaces; server-confirmed shared transactions |
| `KevinBusuttil/neuradix-atlas-team-backend` | Existing Rust Team service, PostgreSQL and posting authority; later reusable Rust domain components |
| `mercantis.core.flutter` / `mercantis.hub.flutter` | Retained source history and migration references; the new apps have no runtime package dependency on these repositories |

Each edition has one root `pubspec.yaml` and the Dart package name `neuradix_atlas_app`. Former Core source lives at `lib/platform/core`, former Core UI at `lib/platform/core_ui`, with existing ERP modules inside the same application. Pure domain code continues to avoid Flutter widgets. The former Core development shell and package workspace are not additional app products.

Distinct interfaces live under `lib/experience/solo` and `lib/experience/team`. Repository defaults select the edition; the Owner/Accountant view preference and optional business capabilities remain separate. Solo uses business tasks and understandable language. Team provides operational and accountant/CFO workspaces, with simpler views still available. Shared rules and controls do not require identical screens. Existing features and history remain accessible.

Both repositories share their consolidation commit and original source histories, so common fixes can be ported with Git. Maintain matching internal engine, accounting, schema and protocol contracts through paired changes and `tool/check_shared_sources.py`. Record exceptions explicitly and track every affected edition when correcting financial behaviour. Architecture and plan copies stay identical. Independent UI work and releases are permitted with tested schema/API compatibility; do not reintroduce a mandatory separate Dart framework package solely to synchronise the repositories.

Executable identities are `com.neuradix.atlas.solo` and `com.neuradix.atlas.team`, allowing separate installations and storage. Preserve persisted DocType names, manifest identities, database schema, document numbers and backup semantics. Existing `com.neuradix.atlas` installations remain intact. Transfer supported books through explicit backup/restore or edition conversion; never silently move a live database or allow two apps to write the same book. Signing, native builds and device checks remain release requirements.

The Team executable cannot fall back to local official accounting when its Team session is absent or removed. Preserve the existing defined offline POS behaviour for a configured Team connection. Solo starts, works and recovers locally without this service. Existing optional Solo-to-Team tooling remains available while cross-application handover is qualified.

The shared embedded Rust engine remains a later staged change, reusable between local Solo and the server. Source consolidation does not establish completion of that migration, all plain-language owner journeys, accountant-report period coverage or commercial acceptance. Those limitations remain explicit in the implementation plan and consolidation status.

### 2.5 Current delivery priority — Team first

Team is the active delivery focus until the product owner changes priority.
Develop and qualify the Team application and backend first; target Team RC and
Team 1.0 before resuming the Solo release programme. The existing M1/M2 Solo
milestone numbers and canonical-document location do not make Solo a prerequisite.
See [Team delivery plan](../team/TEAM_FIRST_DELIVERY_PLAN.md).

Solo remains supported by necessary preservation and shared-code fixes. Its
non-finance audience, independent local operation and offline guarantees remain
requirements. Dedicated Solo UX, accountant-handover expansion, user trials and
embedded Rust rollout are deferred, not cancelled or marked accepted. A Team
release must satisfy its own financial, operational, security, recovery, native
and pilot gates without waiting for Solo-specific acceptance. Shared domain and
contract changes retain the applicable parity/compatibility checks; a future
capability is not advertised in Solo until qualified on its local host.

## 3. Verified starting point

The 30 December review inspected the following main revisions; refresh them before implementation:

| Repository | Revision | Reuse |
| --- | --- | --- |
| `mercantis.core.flutter` | `2ab94efb9e78b3e66b7229c002b30e70761f1bc4` | DocTypes, fields, customisation, forms, local document engine and storage |
| `mercantis.hub.flutter` | `08a7b91108c3273cc142dd31c5944a9ed177ef5a` | Existing application workflows, Solo logic, reports and Team client |
| `neuradix-atlas-team-backend` | `9778d33a0e4414bb389f26af1bfb027fb1b8f9dd` | Rust/Axum/Tokio/SQLx, official commands, PostgreSQL, sync and recovery infrastructure |

Atlas already has dedicated financial/stock tables, posting batches, settlements, reversals, official numbering and idempotent commands. Metadata and much of the local framework are in Dart. Dart and Rust accounting implementations are aligned through shared fixtures.

Observed changes needed include floating-point amounts, generic source-document payloads, fulfilment pooled by item, and FIFO layers rebuilt from stock history in insertion order. These justify a staged domain/storage upgrade; they do not justify recreating the whole application.

Existing CI evidence is useful but does not establish device or pilot acceptance. Several repository documents still record those activities as pending. Implementation work must reconcile those records with actual evidence rather than treating stale status text as proof of completion or non-completion.

## 4. Target runtime

```mermaid
flowchart TB
    UI["Atlas Flutter interface"] --> Solo["Solo local host"]
    UI --> Team["Team Rust service"]
    Solo --> Kernel["Shared Rust domain library"]
    Team --> Kernel
    Solo --> SQLite["Local SQLite"]
    Team --> Postgres["PostgreSQL"]
```

This is the target dependency structure, not the current implementation. Retain the existing Solo engine until replacement components pass compatibility and device checks.

| Layer | Responsibility |
| --- | --- |
| Flutter presentation | Forms, workspaces, guided operations, previews and understandable errors |
| Metadata contract | Entity/field definitions, customisation, workflow profiles and discoverable commands |
| Host/orchestrator | Load authoritative state, permissions, transaction boundaries, locks, retries and persistence |
| Rust domain library | Typed commands, exact amounts, tax rules, allocations, stock/cost rules and posting invariants |
| Storage adapters | SQLite and PostgreSQL representation, queries, migrations and atomic commits |
| External adapters | Optional online services and durable pending-delivery state |

The domain library must not depend on Axum, a mandatory network service or a particular database driver. Pass business date, clock context, identity, configuration and source state explicitly. Keep host-specific I/O out of deterministic financial calculations.

The Team host stays one modular application initially. The Solo host embeds the native library through a versioned bridge and does not start a local HTTP server. Prove packaging and lifecycle behaviour on existing supported targets early; preserve the current engine on a target until its replacement is ready.

Extract components inside existing repository boundaries first. A separate shared-kernel repository may follow demonstrated reuse, with exact version pinning, but is not a prerequisite or a separate product. Retain Flutter; a new Vue interface is outside this evolution.

## 5. Typed commands, amounts and transaction guarantees

Parse flexible wire documents into explicit commands such as post invoice, receive goods, apply payment and reverse posting. Monetary arithmetic must not interpret malformed required input as zero. Preserve existing interface compatibility through adapters, while returning clear validation errors for invalid business input.

Use distinct types for money, price, quantity, exchange rate, currency, company, document/line identity and business date. Define scales, bounds and rounding points per concept. Amounts in APIs and the native bridge use an explicit decimal representation, such as decimal strings plus declared currency/scale; do not convert them through binary floating-point numbers.

PostgreSQL uses suitable `NUMERIC` columns. SQLite uses an exact codec selected and tested in P1: bounded scaled integers where appropriate, or canonical decimal text with exact Rust calculations. Declaring a SQLite column `DECIMAL` alone is not sufficient. Avoid `REAL` coercion and floating SQL aggregation in financial reports; validate the reporting strategy as part of the codec.

Existing supported currencies, units and moving-average/FIFO methods remain supported. An EUR test scenario does not reduce the product's previous scope.

Each official action commits document state, stock/value effects, ledger/subledger entries, settlement effects, numbering, idempotency and required audit together in its authoritative database. The native bridge should expose an operation that can maintain this boundary rather than a sequence of unrelated UI writes.

Shared calculations do not replace concurrency control. The host revalidates versions, source quantities, stock, allocations and period state during the transaction. Preserve current per-company Team posting serialisation initially; reduce contention only with measurements and invariant tests. Solo serialises local writes appropriately.

External delivery happens after commit through an outbox or equivalent durable queue. A retry reuses the original business operation and cannot create another invoice or payment. Previews never post and must be revalidated when the user confirms.

## 6. Hybrid data model and transaction relationships

The previously agreed accounting controls and mandatory internal cost history remain requirements. [Accounting baseline and retained controls](ACCOUNTING_BASELINE_CASES.md) preserves the ACC-01–ACC-09 catalogue, interim clearing, original cost bases, stock counts, write-downs and optional cost-detail rules. The return and closing contracts below extend those requirements.

Keep flexible draft documents, extension data and immutable posted snapshots. Introduce strongly constrained relational structures where identity, allocations and financial integrity matter. Preserve existing dedicated ledger tables wherever their semantics remain suitable.

| Concept | Required relationship | Evolution from Atlas |
| --- | --- | --- |
| Company and identity | Immutable internal identities, company scope and separate business numbers | Keep legacy IDs/numbers mapped; do not renumber historical documents |
| Parties and items | Explicit company-specific trading/valuation settings and reusable references | Normalise as needed without discarding existing master payloads |
| Orders and fulfilment | Stable order-line, shipment/receipt-line and invoice-line IDs | Replace item-total matching for new typed flows with quantity allocations |
| Source references | Enforced links to economically significant source records | Retain legacy document links and snapshots while adding typed associations |
| Inventory dimensions | Canonical enabled warehouse/location/batch/serial/status combinations | Extend company/item/warehouse positions only when the capability is enabled |
| Inventory movement | Dated physical quantity event linked to its source line | Preserve current stock ledger history and introduce compatible views |
| Inventory value | Initial value and dated value-only adjustments linked to movements | Add explicit adjustment and attribution records |
| Costing | Receipt layers and issue allocations with method/version provenance | Replace repeated history reconstruction incrementally |
| Reservations and balances | Commitments distinct from actual quantities; reconcilable current balances | Maintain transactionally and provide rebuild/reconciliation tools |
| Customer/supplier entries | Invoice/payment/adjustment entries linked to dated settlements | Existing shared party-transaction table may remain with stronger constraints |
| Returns and credits | Separate source-line allocations for goods returned, invoice amounts credited and payments/refunds applied | Reuse valid existing return records; add missing links and enforce cumulative limits without merging unlike effects |
| General ledger and tax | Balanced vouchers, immutable entries, tax inputs/results and source links | Extend existing records while preserving posted identities and constraints |
| Financial dimensions | Explicit valid values attached to posted entries | Extend existing cost-centre support when required |

The physical and financial date distinction must support goods received before billing and delivered before invoicing. Posting date and recorded timestamp answer different questions and are stored separately. Multiple receipts may fulfil one order line, and an invoice line may allocate quantities across multiple receipts. Repeated SKUs at different prices must remain distinguishable.

A typed record and its JSON snapshot are not independent writable sources of truth. Assign ownership by record/command; commit the authoritative record and its projection together. Generic CRUD cannot change posted monetary, quantity, tax or allocation facts. Readable SQL views expose a coherent transaction model for reporting.

Company-scoped foreign keys and commands prevent accidental cross-company links. Distinguish tenant/customer ownership from legal entities before supporting company groups. Database-per-tenant hosting remains an option; do not force an immediate hosting migration on existing installations.

### 6.1 Reusable stock relationships and migration compatibility

The logical model must distinguish a transaction origin, quantity/stage events, value entries, fulfilment/financial-recognition allocations, cost allocations, commitments and a related-operation identity. Reuse existing records where they already provide these responsibilities; this is not a requirement for seven new tables. One source line can have multiple receipt/delivery portions, dimensions, invoices and adjustments.

Retain entered quantity/UOM, stock quantity/UOM and the conversion/rounding used when posted. Retain original receipt age for costing independently of the opening-entry date. Group transfer shipment, receipt, transit and scrap legs; likewise preserve input/output cost lineage for supported conversions and production. Keep the actual physical batch allocation separate from the valuation allocation where the configured financial dimensions allow a shared cost pool.

Advanced workflows need explicit effects for registration, picking, physical fulfilment and financial recognition. Define which stage changes each quantity balance so the same goods are not added again when a receipt becomes invoiced. The dates available on the source must remain distinguishable: inventory-effective date/time, physical posting date, financial/value posting date, source-document date and source-recorded timestamp where available. Atlas records the actual import timestamp separately; missing source timestamps are unknown, not invented.

Configurable policies and extensions hold variations such as quotation/order commitments used by POS availability, return-reason/worker destination dimensions, undelivered batch allocations, insurance/charge attribution and rounding, deposit handling and contribution-report components. Evaluate each variation as a reusable capability or scoped extension. A stock import does not by itself implement every source application's load-reconciliation, deposit or rebate workflow. Each workflow required by a particular deployment must have a declared supported implementation or compatible adapter before its cutover.

### 6.2 Sales and purchase returns: posting contract

A return is a linked business operation with independently recorded goods movement, credit and payment effects. A request/negative order line alone does not post any of these. Preserve the original transaction and add dated events; do not implement a return by deleting the original sale/purchase or rerunning it under current master data.

| Business situation | Goods effect | Credit/payment effect |
| --- | --- | --- |
| Customer returns delivered goods before invoicing | Receive the eligible quantity and reverse the attributable issue cost under the active policy | Adjust the remaining quantity to invoice; no credit against a nonexistent invoice and no invented refund |
| Customer returns goods after invoicing | Receive goods once, including a separate-day receipt if needed | Issue the eligible customer credit once; allocation or refund is separate |
| Goods are sent back before the supplier invoice | Remove the eligible received quantity and reverse its receipt accrual/value effects under the active policy | Reduce the remaining quantity to bill; no supplier credit is required solely because goods moved |
| Goods are sent back after the supplier invoice | Remove goods once; identify the supplier return awaiting credit | Record the supplier credit independently when justified; a refund or credit allocation is a separate event |
| Price allowance or correction without goods movement | No quantity movement; any required value-only inventory/cost adjustment is explicit | Record the relevant credit/tax/party effects without consuming the quantity eligible for a physical return |
| Credit precedes the goods return | No stock movement until goods are actually received/dispatched | Post the permitted credit and show the unmatched goods obligation; subsequent movement cannot credit again |
| Exchange or replacement | Record return and new issue as distinct linked effects; they may belong to one mixed sales order | Retain gross sale and credit facts and settle their balance once under the supported document policy |

The following invariants are mandatory for a replacement return path:

1. **Source and allocation identity.** Link goods returns to the original receipt/issue portions and credits to the relevant invoice lines. They may be different documents and have different dates. Preserve company, party, item, source line, UOM conversion, warehouse/location, batch/serial and costing references. Repeated items and different source prices must remain distinguishable. Use a related-operation identity to connect the stages without treating them as one mutable status.
2. **Independent cumulative limits.** Validate quantities returned against eligible confirmed receipts/deliveries, net of effective prior returns and reversals. Validate invoice credits against the remaining eligible billed quantity/value, including prior credits, discounts and taxes. Track price-only allowances separately from physical-return quantities. Lock/revalidate these limits at commit, including concurrent requests with different idempotency keys. A retry or subsequent combined document must not duplicate a prior stock, credit or payment effect.
3. **Stock availability and disposition.** A supplier return must remove actual eligible goods from their current location; already-sold stock is not automatically available to return. Customer returns identify sellable, inspection/quarantine or damaged disposition where applicable. Damaged goods physically received remain traceable; write-down/disposal is an explicit linked operation. A credit for goods retained/disposed of by the customer does not create fictitious warehouse stock. Preserve verified negative-stock/offline POS policies without using them to conceal impossible return identities.
4. **Pricing is distinct from cost.** Default the customer/supplier credit from the original commercial terms, attributable discounts and tax facts; permitted differences have explicit reasons. The sales credit amount is not the stock restoration value. For the new source-linked actual-cost flow, a sales return restores attributable original issue cost, including applicable adjustments known at posting, with continuing source cost lineage. Define deterministic allocation where an original issue used multiple layers. For purchase returns, the supported costing method/policy determines the carrying value removed, independently of the supplier credit. Preserve existing verified return-to-source-cost behaviour; do not silently substitute today's purchase price or change an average-cost policy during upgrade.
5. **Differences are posted explicitly.** Supplier credits can exclude freight, include a restocking charge or differ from the carrying value removed. Attribute nonrecoverable cost, fees, tax and any return variance to declared accounts under the supported policy; do not leave unexplained balances in receipt/return clearing or force the stock value to equal the credit. Retain document and accounting currencies and explicit exchange/rounding differences. A source-derived return uses stored tax facts and applicable dated correction rules, not an unreviewed current tax rate.
6. **Later cost adjustments follow the lineage.** A cost change may reach goods still held, goods already sold, customer-returned goods, goods sent back to a supplier, or replacement issues. Version the allocation policy and account for each amount once. Do not retain both the old issue-cost adjustment and a duplicate return adjustment. Past reports use postings effective by their cutoff; later costs do not silently rewrite closed-period results.
7. **Billing and settlement remain explicit.** An unbilled return normally reduces the quantity still to invoice. If the commercial documents instead bill the original gross quantity and credit the return, link both so the same goods are not billed/credited again. A credit on a paid invoice creates available customer/supplier credit; it does not create another payment automatically. If an advance or deposit already exists before invoicing, refund or reallocate that recorded balance under its applicable policy; do not invent an invoice merely to enable the refund. Record refund/payment allocations and their remaining balances independently, with retry protection. Returns do not automatically reopen orders for replacement or authorise another invoice; any replacement/reorder obligation is explicit.
8. **Reversal and legacy continuation.** Cancelling an incorrect return uses linked reversal events and checks later credits, refunds, reissues, cost changes and period locks. Reverse or compensate dependent effects through an explicit supported sequence; do not delete history, lose a refund or restore goods that have already been reissued. Imported original documents and unfinished returns retain their source links and outstanding quantities/credits. Where an original source is genuinely unavailable, an existing supported unreferenced-return path requires a declared valuation/tax basis, permissions and visible provenance; it must not invent historical links.

### 6.3 Mixed sales orders with positive and negative quantities

**One normal sales order may contain positive sale lines and negative customer-return lines, including the same item on both signs.** Keep this workflow in Solo and Team wherever supported by the baseline; do not force separate orders or a separate return module. Draft lines can be entered naturally. Each return line records its return intent and links to the original delivery/invoice where available; source eligibility is resolved before the affected posting.

Every line has a stable identity, direction, gross requested quantity and its own fulfilment, credit/invoice and cost allocations. A negative line is an intention to receive a customer return, not proof that stock is already back. Positive lines drive delivery/issue requirements; negative lines drive the appropriate return receipt and, when applicable, credit requirements. Partial delivery, partial return, billing and credit may occur on different dates and in either permitted order.

Do not net positive and negative quantities by item, order or invoice to derive stock movements, reservations, return limits, cost, tax or completion. Expected returned goods do not become available stock or satisfy an outgoing reservation until actually received into an eligible sellable location. A combined confirmed exchange may use goods received within the same atomic operation only after quantity, identity, disposition and availability checks under the declared policy; inspection stock is not automatically sellable.

For example, “Deliver 5 · Receive return 2” retains both tasks even if the net quantity is 3. “Deliver 3 · Receive return 3” still requires both movements when net quantity is zero. Show delivery and return progress separately, with gross sales, returns and net amount in the commercial summary. A zero-net order is not automatically completed, discarded or treated as a no-op. Returns and new deliveries may have different costs, discounts, tax treatments and locations even for the same item.

The posting policy must declare whether a localisation/channel supports a mixed signed invoice or produces linked sales-invoice and credit-note documents from the same order. Preserve supported behaviour and required legal/fiscal document semantics; a split document policy must not force users to recreate the sales order. In either representation, keep line-level source references and post each gross sale/return effect once. A negative line included in the mixed invoice's net receivable must not also generate a second standalone credit or silently reduce the original invoice's outstanding balance. Specify one party-entry/settlement owner and show which invoice any credit is applied to. An unpaid original invoice and a new invoice remain separately reconcilable.

Changing or cancelling a posted line cannot flip its direction or erase its allocations. Use the supported correction sequence. Mixed orders, their signed-line links, partial progress and pending credit/refund work must survive imports, upgrades and Solo-to-Team migration. The acceptance cases in plan section 6.1 include both nonzero-net and zero-net orders.

## 7. Inventory and reporting behaviour

Separate physical tracking dimensions from valuation scope. An optional batch/status field must not silently change the cost pool. Preserve a book's existing valuation method and scope during migration; a deliberate change of method needs a separately defined conversion process.

For new costing flows, persist receipt layers, quantities consumed by each issue, subsequent value adjustments and their accounting effect. Define ordering for effective dates and backdated entries explicitly; insertion order alone is not a complete backdating policy. Preserve return-to-original-cost behaviour with source attribution.

The new proof scenario, excluding tax and extra charges, is:

| Event | On hand | Stock value | Cumulative cost of sales |
| --- | ---: | ---: | ---: |
| Receive 100 units at estimated €10 | 100 | €1,000 | €0 |
| Sell/deliver 60 units | 40 | €400 | €600 |
| Supplier invoice establishes €12 purchase cost | 40 | €480 | €720 |

The €200 variance is attributed as €80 to remaining inventory and €120 to issued stock. Quantity does not change. The invoice, receipt, issue, adjustment and vouchers remain traceable. Include partial invoices, returns, additional charges and period boundaries in the design, rather than assuming this simple example covers all cases.

This example specifies the intended Atlas actual-cost adjustment path; it is not a claim that every ERP or costing policy uses the same allocation. Preserve existing supported methods and declare their handling of price differences, returned goods and closed periods before activation. Invoicing does not prevent later attributable costs.

Before enabling each new path, specify physical/financial negative-stock treatment, backdating, unpriced receipts, rounding residuals, closed-period adjustments and production dependencies. Preserve existing supported behaviour through compatibility routing until its replacement is verified. In particular, do not impose a new blanket stock prohibition that breaks the existing offline POS contract.

Financial corrections use explicit reversals or adjustments. Closed periods retain their recorded accounting basis; later supplier costs follow a declared current-period adjustment or authorised reopening policy. Version new costing algorithms and configurations so history remains explainable.

Contribution reporting distinguishes original posted cost, adjustments posted by a selected date and latest attributed cost. Customer/vendor outstanding reports use entry and settlement history effective at the cutoff, including later reversals, rather than today's open balance. Reports intended to reproduce what was known at an earlier time additionally use recorded-time cutoffs.

Financial recognition replaces the provisional value for the quantity recognised; it does not add a second stock quantity or leave both values counted. For example, before any issues, receipt of 100 at provisional €10 followed by an invoice for 40 at €12 gives a current value of €1,080: 40 × €12 plus 60 × €10. Full invoicing at €12 gives €1,200; a subsequent capitalisable €100 charge gives €1,300. Preserve the original events and dated replacements/adjustments. Financial recognition is distinct from payment and from completion of all later costing adjustments.

### 7.1 Finance reports and return reconciliation

Provide ordinary Inventory valuation, Inventory-to-ledger reconciliation, Goods received not invoiced, Deliveries awaiting invoicing, Customer/supplier returns awaiting credit, Credits awaiting returned goods, Customer/supplier balances and Cost adjustments reports. Include invoiced-before-received/delivered exceptions where supported. Derive open amounts from dated matched allocations, including returns and reversals; do not equate a document's latest header status with its historical balance.

An accountant selects a date and sees the valuation basis, inventory carrying value, corresponding ledger balances and explained reconciling items. For the existing perpetual path, keep stock/value events and their GL effects committed together. An alternative posting policy requires explicit scope and reconciliation evidence; terminology changes alone cannot introduce a temporary ledger/subledger divergence. Original-posted, as-of adjusted and latest-attributed contribution views are clearly named, with the current-period impact of late adjustments visible.

Show separate gross quantities/amounts for sales, customer returns, purchases and supplier returns, plus net totals. Mixed-order totals cannot hide either side. Trace each return from original line through goods movement, cost reversal/adjustment, credit, tax and refund/allocation. Report pending stages and explain any difference between a stock return value and a commercial credit. Price-only credits change the applicable financial/value reports without appearing as units returned. The plan's numeric return fixtures are design expectations to be implemented and independently verified, not completed test results.

### 7.2 Stock closing in the ledger: adjustments, comparisons and traceability

**Every posted inventory-cost adjustment generated by stock closing must appear as a dated, value-only entry in the ordinary stock ledger, with quantity change zero.** A GL-only change, an overwritten original movement or a hidden change to a current balance does not satisfy this requirement. Reuse the canonical value-entry model and expose it in the ledger; this does not require duplicating a posting in another independently writable table.

The original receipt, issue or return keeps its posted quantity, value, unit cost, date and source identity. Subsequent adjustments accumulate through linked entries. The default ledger includes quantity movements and value-only adjustments, including adjustments to fully consumed receipts, zero-on-hand items and earlier returns. An explicit movement-only filter may hide adjustments, but must label that limited view and its totals; zero quantity alone is never a reason to discard a value event.

Closing applies only cost differences still requiring allocation under the active policy. Costs already posted by a supplier invoice, landed-cost operation or earlier close must not be allocated again, even under a new run ID. A run with nothing to adjust can complete with no new value/GL entries. This visibility requirement does not impose mandatory monthly closing on simple installations, replace immediate costing, change supported methods or require a replica of another ERP's close algorithm.

**Required ledger and drill-down information**

| Field group | Required information |
| --- | --- |
| Identity and scope | Ledger/value-entry ID, entry type, company, item, stock UOM, currency, warehouse and enabled tracking dimensions, valuation method/scope |
| Dated effect | Accounting posting date, actual recorded timestamp, deterministic order within the posting batch, signed quantity change and signed inventory value change; retain original/source dates separately |
| Original transaction | Original stock movement ID and date; origin type, business document and line; receipt/issue/return and cost-allocation references; preserve the positive or negative sales-order line identity |
| Adjustment and cost source | Adjustment document/line, closing run and posting-batch IDs, source invoice/charge/revaluation document and line, reason and policy version |
| Accounting | GL voucher IDs, exact GL entry IDs and amount allocations for inventory, COGS and other relevant accounts; source-document links alone are insufficient |
| Comparison | Original posted amount, prior effective adjustments, value immediately before the selected run, selected-run adjustment and value after; quantities before/after and appropriately labelled original/adjusted unit costs |
| Audit and correction | Posted/preview/run status, recorded actor, reversal-of and replacement/correction references, and the report/snapshot basis used for a comparison |

The GL linkage supports multiple entries per adjustment and consolidated GL lines through explicit amount allocations. Provide navigation in both directions: closing run → value entry → original movement/document line → relevant GL entries, and GL entry → contributing value entries/origins. Company and access permissions apply to both directions. Store the accounting links with the value effects in the same authoritative posting transaction.

Unit cost on a zero-quantity adjustment is blank/not applicable; an optional affected-quantity basis is explanatory and must not change stock. Adjusted unit cost belongs to the original nonzero-quantity movement/projection and follows its declared cost basis. Running quantity and valuation remain scoped to the selected item/dimensions/currency; do not aggregate incompatible units or currencies into a misleading unit cost.

**Two complementary views**

1. **Stock ledger:** original movements followed by dated adjustments/reversals. Show zero-quantity value entries by default, with original transaction, closing run and GL links. Orders, ordinary picking, invoice-only entries and payment matching do not acquire stock rows merely to appear in the timeline when they have no stock quantity or valuation effect; they remain linked business history.
2. **Before / Adjustment / After:** select a closing run and a consistent scope/basis. For each original movement and the totals, show original posted value, previous adjustments, before value, this run's signed adjustment and after value. Include stock quantity, inventory value and applicable COGS; show gross-profit effect only when matching revenue/cost scope is explicit. These are projections of the same ledger, not additional postings. The second close starts from the first close's adjusted position, not from the unadjusted original cost.

Capture a run manifest/checkpoint sufficient to reproduce the compared input state, affected origins, source costs, policy and posting batches. Revalidate changed source versions at commit; do not mix unrelated intervening transactions into the selected run's delta. A multi-batch run reports its progress and cannot claim final reconciled completion while required batches or GL links are missing. Preserve existing bounded processing and targeted allocation updates rather than requiring full-history replay for each row.

**Worked closing example — same mixed sale/return order**

The following illustrative entries correspond to plan fixture N5. A +10 sale and -2 customer-return line share one order. The returned units came from an older sale at €8 cost; the new sale consumes the separate receipt shown below at €10. A later €40 freight bill applies only to the 20-unit receipt. The bill is already recorded as Dr Freight costs awaiting allocation €40 / Cr Supplier payable €40; closing allocates that pending cost without booking the bill again. Assume an open period, EUR and no VAT.

| Entry | Event and original link | Quantity change | Signed stock value change | Visible before this close? |
| --- | --- | ---: | ---: | --- |
| SL-001 | Purchase receipt: 20 at €10 | +20 | +€200 | Yes |
| SL-002 | Delivery: 10 from SL-001, positive order line | -10 | -€100 | Yes |
| SL-003 | Customer return: 2 at original €8, negative order line; linked to an earlier delivery | +2 | +€16 | Yes |
| SL-004 | Closing receipt-cost adjustment, linked to SL-001 and freight bill | 0 | +€40 | No; added by this close |
| SL-005 | Closing issue-cost adjustment, linked to SL-002 and the same freight allocation | 0 | -€20 | No; added by this close |

SL-004 posts Dr Inventory €40 / Cr Freight costs awaiting allocation €40. SL-005 posts Dr COGS €20 / Cr Inventory €20. Both entries and their GL effects form one atomic posting batch. Their net effect is Dr Inventory €20 + Dr COGS €20 / Cr Freight costs awaiting allocation €40. A running subtotal of €156 between the two value rows is only within-batch arithmetic; it is not a separately committed book balance. The completed batch leaves €136. More generally, dependent adjustment/counterpart lines must not become separately visible as committed partial effects.

| Measure for the same scope | Before closing | This closing | After closing |
| --- | ---: | ---: | ---: |
| Stock quantity | 12 | 0 | 12 |
| Inventory value | €116 | +€20 | €136 |
| Net COGS for these sale/return movements | €84 | +€20 | €104 |
| Net sales | €160 | €0 | €160 |
| Gross profit for these sale/return movements | €76 | -€20 | €56 |
| Customer outstanding after matched payment | €0 | €0 | €0 |

The original receipt's attributed value becomes €240, the delivery's signed attributed value becomes -€120, and the return stays +€16. Remaining stock is 10 × €12 + 2 × €8 = €136. Do not apply the new receipt's freight to the unrelated returned units. The close changes cost attribution, not the sale quantity, customer invoice, credit amount or payment allocation.

**Historical reports, reversals and recovery**

An accounting as-of report includes only events effective by its posting-date cutoff. A cutoff before the closing adjustment's posting date retains the €116 balance in this example. Distinguish that view from a selected run's before/after checkpoint, which may compare two states on the same posting date. To reproduce what was actually recorded when an earlier report was issued, also retain the recorded-time/report-version basis. An authorised backdated posting or reopening can change the current effective-date view; it must not erase the earlier recorded report basis or be presented as if it had always existed.

Closed-period rules continue to apply: later costs use the permitted current-period adjustment or explicit authorised reopening process. Reverse/correct a closing through dated linked value and GL entries, with dependency checks for subsequent issues, returns and costs. Preserve the original adjustment rows and run history. Reports apply the dated reversals; they must not remove an original row solely because its current status later becomes reversed. Retry/restart must not duplicate value or GL effects, and restore/import must retain the links and comparison basis. Use the same rules in the Solo local host and Team authority for their supported scope.

## 8. Metadata and developer experience

Preserve DocTypes, fields, custom fields, property overrides, forms, workflows, print layouts, imports and extension data. Define a portable versioned metadata package consumed by the Flutter runtime and the authoritative host.

For Team, the server owns applicable metadata, permissions, command registration and configuration versions. Clients cache validated packages for drafts and display. For Solo, installed packages and applicable rules are local and can be evaluated without contacting the Team service.

Base schema migrations define core persisted facts. Metadata describes those fields and exposes registered actions; it does not independently redefine accounting behaviour. Simple custom fields/layout changes need no Rust compilation. New domain behaviour is a tested code extension. Dynamic entities can retain generic storage initially; add typed extension tables when relationships or query needs justify them.

Treat custom expressions as bounded, versioned rule configuration and preserve existing expression semantics where supported. UI conditions may improve usability, but cannot bypass host validation. Team must check role, company and field/action permissions on APIs, exports and jobs. Solo applies its local equivalent without a mandatory identity server.

Schema, metadata, kernel, API and native-bridge versions form a compatibility contract. Unknown user data must be retained through upgrades and exports. A schema change requires an explicit migration; a metadata edit cannot silently mutate a production ledger schema.

## 9. Offline contract and edition transition

Solo's offline contract covers the installed, supported business capability set: customers/suppliers/items; supported sales, purchase, payment, stock and journal operations; corrections; configured local workflows; reports; local output/export; and local backup/restore. Required templates, fonts/assets and rules must ship or be available locally before a feature is described as offline-capable.

Test first launch after installation of the complete app package, restart after a long disconnected period, supported transactions, app termination during posting, offline reporting, export and clean restore from local backup. Permission to install/update an OS app is separate from ongoing bookkeeping; core operation must not require a periodic network check.

Team preserves its official command boundary. Offline drafts are not official shared financial records. Existing offline till sales retain their provisional/local and server-confirmed states, unique till numbering, idempotent confirmation and reconciliation behaviour. Changes to that contract require their own migration and acceptance cases.

A Solo-to-Team move is an explicit ownership transition: reconcile the local book, import into the destination, confirm totals/identities/metadata and unfinished work, then switch the recognised authority to Team. Mark the controlled source installation read-only and record the source-book identity and migration generation. Team rejects submissions from stale authority instead of treating them as new official history. Pending POS operations and queued external deliveries must be accounted for. A Team-to-Solo export of records is not automatically a supported return to independent authority; that would require a separately designed process.

A fully offline old executable or restored pre-migration backup cannot be remotely revoked. Such a copy may still record divergent local work; it is no longer the authoritative continuation of the migrated book. Detect its lineage when it reconnects or is imported and require explicit reconciliation of those transactions. Test restoring an old Solo backup after the Team move. The one-writer rule defines accepted authority and controlled cutover; it does not promise global control over every offline copy.

## 10. Migration, compatibility and recovery

Apply expand/backfill/verify/switch/retire migrations per bounded component. Preserve source bytes and a reconciled baseline, add new structures without destructive replacement, populate deterministic mappings, compare results, then switch one authoritative command path. Retire old structures only when compatible clients, integrations and rollback requirements permit it.

Historic facts remain authoritative. Do not rederive historic GL, tax, settlements or COGS from current master data. Do not invent historic receipt/issue allocations where the old records cannot establish them. Carry explicit legacy provenance and reconciled remaining opening layers, and retain access to historical details.

The floating-point to decimal transition needs a canonical conversion specification per field, including scale, original representation, currency and report rounding. Compare document totals, GL by account/period, AR/AP, tax, stock quantities/value and open allocations. Preserve the accounting totals actually recorded. Any genuine correction is a separately authorised adjustment, not a concealed side effect of migration.

Differential evaluation may compute old and new results for comparison but cannot post both to live books. Each book/component has one active writer and a recorded schema/kernel policy. Existing fixtures are regression evidence; independent expected outcomes must adjudicate known defects rather than treating the old engine as universally correct.

Verify operations crossing the cutover: settle a legacy invoice, reverse a legacy posting, return goods issued under the earlier engine and apply a new cost adjustment to a preserved legacy receipt. Use stored historical facts and explicit legacy adapters; before/after totals alone do not prove these lifecycle operations remain correct.

Before a migration, produce a usable backup and recovery record. Make migrations transactional or explicitly restartable with durable checkpoints. Before new-format writes, a failed staged conversion can be discarded or the original backup restored. After new-format writes, use forward recovery or a verified reverse migration that preserves subsequent transactions. Do not recommend installing an old binary over a newer database, or restoring an old backup and losing new work.

Backups include database state, attachments, customisations and metadata/version information. Restoration must work with a compatible packaged application and required local recovery material, without a Solo server dependency. Test interruption and recovery on real supported devices.

### 10.1 Configurable migration profiles

Support an **opening position plus transaction-level history** as a reusable adoption route. A customer profile declares source instance and adapter version, legal entities/books, business timezone, opening boundary, approved reporting basis, pilot period, history window, mappings and actual handover checkpoint. None of these dates or identities is a product constant. A fresh installation does not require migration.

| Boundary | Product contract |
| --- | --- |
| Source baseline | Consistent snapshot/export and an approved closing/reporting basis immediately before the opening boundary |
| Opening | Configured business date/time, ordered before ordinary activity at the same boundary |
| Proof period | Declared transaction window and reporting cutoffs used to qualify that deployment |
| History window | Opening through the actual handover boundary, extended as necessary while the source remains live |
| Production cutover | Separate operational date/time and final source checkpoint; it is not inferred from the opening date |
| Audit time | Actual ingestion/recording time, distinct from source business and accounting dates |

Current source balances and open flags do not automatically reconstruct an earlier cutoff. Each adapter must establish prior state using the available transaction, settlement, posting and reversal evidence or appropriate earlier snapshots. An approved final reporting basis is distinct from what was known at the original time. Mark missing evidence explicitly and do not fabricate historical allocations or timestamps. Later source changes affecting an accepted baseline require a versioned correction/rebuild policy.

### 10.2 Opening package and earlier dependencies

| Opening component | Required content and continuity |
| --- | --- |
| Ledger | Approved brought-forward balances by company/account/required financial dimensions and year-end treatment; opening is excluded from period turnover/expense |
| Physical inventory | Quantities by enabled dimensions, including relevant batch/serial/status, locations and transit positions |
| Valuation | Remaining quantities/values by valuation scope and supported cost method, original receipt age/origin, recognition state and usable cost links; averages do not replace required FIFO layers |
| Unfinished stock/cost processes | Unbilled receipts/deliveries, unsettled issues including relevant zero-on-hand origins, partial transfers, negative positions where present and production/WIP dependencies |
| AR/AP | Individual invoice/credit/payment residuals at the cutoff, with currencies, due dates and original references reconstructed through dated settlements/reversals |
| Orders and commitments | Remaining portions and fulfilment/reservation links, retaining completed references without duplicating their movements |
| Other enabled modules | Required opening schedules and references aligned with the GL, separately scoped for each supported module |

Distinguish reference-only records, opening effects and post-opening events. An earlier receipt carried in opening must not create another physical receipt when its invoice is imported later. A fully settled old invoice retained only to support a return must not create a new opening receivable. Expand dependencies until every in-scope event and unfinished operation has resolvable references or a tested legacy representation; do not filter solely by creation or physical-movement date.

Opening effects precede ordinary activity at the configured boundary; original receipt/document dates remain independent. The approved opening GL owns opening control balances. Stock, party and other subledger imports link to it without independently generating those balances again. Every temporary opening-clearing amount must reconcile or have an explicit, reviewed disposition before activation.

### 10.3 Canonical import, provenance and posting ownership

Provide a dedicated, versioned historical-import command in the authoritative host. It maps verified source-posted facts into ordinary Atlas documents, stock/value ledgers, party/tax entries, allocations and GL. Standard reports use those canonical records with visible source provenance; an external archive alone does not provide operational continuation.

Preserve original document/line identities, numbers, currencies, quantities/UOM conversions, costs, dated adjustments, vouchers and account/dimension attribution. Historical import preserves the source's recorded basis; native commands calculate subsequent activity under the applicable Atlas rules. Do not rerun current pricing, tax or costing over imported posted history. Imported facts are immutable; supported corrections use linked adjustments/reversals. Missing historical detail stays labelled, while dependencies required for future operations need resolvable records or a tested compatibility adapter.

Define one owner for each economic posting. Mapped source vouchers supply historical GL effects; document, stock, tax and party imports link to those effects without posting them again. Valuation records and their GL effects are linked representations, not duplicate additions to a balance. Reconcile summary fields against detailed events; do not add accumulated adjustment totals on top of the entries they summarise. Source close/recalculation effects and reversals can be preserved without implementing the source's complete close algorithm.

Imported identities include source system/instance, legal entity, optional partition, record type and stable record/line key. Split events require deterministic component/event identities. Preserve source identifiers exactly, including values outside floating-point integer precision. The manifest records source checkpoint, baseline, schema/mapping/policy/adapter versions, counts/control totals and migration generation. Keep native Atlas IDs separate and maintain referential maps across packages.

The importer enforces company boundaries, identity, exact amounts, references, balanced accounting and period policy. It is not generic ledger CRUD. Extraction and source-table/status knowledge belong in adapters outside the Rust kernel. Customer account mappings and exceptional rules belong in scoped profiles/extensions. Prepared portable packages need no live source connection during loading; any Solo import path retains offline operation and requires its own host-level evidence. Disable emails, payment requests, dispatches and other external business side effects during historical loading.

### 10.4 Bulk execution, restart and source changes

Stage once, resolve mappings and validate identities/references/amounts in sets. Commit bounded dependency-complete batches atomically with durable checkpoints. Rebuild derived balances at defined stages or affected scopes; reconcile opening and reporting periods in bulk. Avoid per-row full-history costing, repeated global validation and reprocessing unchanged packages. Benchmark extraction, transformation, loading and reconciliation separately.

Reapplying a package/event identity has no additional effect. A changed payload for the same identity is a conflict/source change, not a new posting or something to skip silently. During rehearsal, rebuild a disposable target from versioned packages or apply a defined auditable supersession/reversal procedure. Preserve source evidence and mapping versions. Conflicting identities, unbalanced vouchers or unresolved operational dependencies block the affected batch with a precise exception report.

Change capture covers updates, reversals, cancellations, deletions where applicable and backdated events, including records created before opening. Changes effective before opening can require a revised opening baseline and reconciliation of affected periods. An insert-only feed or business-date watermark is insufficient without additional completeness evidence. Each adapter documents how it establishes consistent source coverage across changes and restarts.

### 10.5 Product qualification and deployment acceptance

Use independent expected results to test opening-only balances; cross-boundary receipt/invoice recognition and partial invoicing; returns and settlements against earlier documents; late costs on remaining/already-issued stock; transit/WIP continuity; dated adjustment/reversal reports; repeated items/UOMs; commitments; retry/restart safety; and native continuation from imported origins.

At declared cutoffs, reconcile quantities by physical dimensions; valuation by cost scope; inventory/interim/WIP control accounts; period COGS; full trial balance; dated AR/AP residuals; tax where included; and cost attribution. Use stored accounting-currency and quantity precision, classify representation/rounding differences and allow no unexplained residuals or convenience balancing entries. A selected-item test cannot establish a full-company financial reconciliation. Missing real-data scenarios are exercised in isolated synthetic fixtures, not invented inside a source-derived book.

Prove the same product build with independent profiles using different identities, account/dimension mappings and dates, plus a fresh book without a migration adapter. Synthetic independent profiles are sufficient for portability qualification. Prove native follow-on actions on a separate restored copy; keep them out of source-derived books used for subsequent historical imports. Qualify each advertised source adapter, version and host/edition against its declared capability matrix; success on one source/host does not prove all adapters or editions.

Product capability evidence and a customer's data reconciliation are separate records. The product plan defines reusable work packages and release gates; each customer deployment plan specifies its data period, scenarios, expected reports and acceptance owners.

### 10.6 History expansion and operational handover

After the declared proof period is accepted, extend imports through the actual handover checkpoint with retained per-period reconciliation. The source remains live authority during rehearsal/catch-up; imported rehearsal books are not a second live writer. Keep native numbering, scheduled jobs, integrations and queues under an explicit cutover policy.

At handover, stop source business posting for the in-scope companies, obtain a final consistent checkpoint, import all changes through that boundary, reconcile balances and unfinished operations, and record the single-writer switch. Retain authorised source evidence for inquiry/audit. After native Atlas posting starts, recovery preserves and reconciles new target transactions; restoring an earlier migration snapshot alone is insufficient.

Opening-plus-history migration preserves posted results, reconciled opening/cutover positions, normal reporting and tested continuation of supported operations. Reproducing every internal historical algorithm of another ERP, recalculating old history or changing a valuation method is a separate scope.

## 11. Implementation phases and release controls

| Phase | Result | Main architectural obligation |
| --- | --- | --- |
| P0 | Baseline and preservation catalogue | Account for every existing workflow and data contract; define reusable adoption and extension boundaries |
| P1 | Typed decimal contracts and native feasibility | Prove exact representations and an embedded route without changing live books |
| P2 | Stable line identities and versioned relational storage | Explicit ownership, return/credit links, mixed-order directions, migrations and opening reconciliation |
| P3 | Stronger inventory/cost allocation | Traceable movement/invoice links, returns, visible closing adjustments with GL links and continuation from preserved legacy layers |
| P4 | Metadata authority and workflow profiles | Familiar accounting language, simple/mixed workflows, stock-ledger before/after comparisons and reconciled reports |
| P5 | Incremental Solo shared-kernel adoption | Local atomic operations, offline parity and supported-device packaging |
| P6 | Integrated upgrade, source handover and edition-transition rehearsals | Preserve history, customisations, recovery and one posting authority |
| P7 | Device/customer acceptance and staged release | Evidence for actual installed use, not only code or CI results |

Detailed dependencies, work packages and acceptance evidence are in the companion plan. P4 contract/profile work can progress independently after P1; production cutover waits for its affected P2/P3 migrations and tests. Existing commercial pilot work can continue on a stable supported baseline while new architecture develops in isolated branches.

P0–P7 is the commercial product evolution roadmap. Reusable historical import and source-adapter qualification span those phases. Customer delivery plans depend on the product capabilities they use; their source profiling, data loads and handover are separate delivery workstreams. A bounded Team migration capability can be proved before every Solo component is ported, but host/edition claims require evidence on that host. Product releases follow their declared feature and quality scope, while each customer migration separately qualifies its data, workflows and cutover.

Use small reviewable changes and exact cross-repository pins. Run targeted checks for affected packages; financial, storage, sync and protocol changes require their relevant full regression/integration suites. Run platform builds/native integration when the bridge or packaging changes, and full candidate checks before release. Documentation-only changes do not need repeated device builds. Avoid duplicate CI runs on the same revision and record representative performance measurements before optimisation.

Normal posting should use current balances and durable allocations rather than repeatedly scan all history. Bulk migration should stage data, validate references in sets and commit bounded batches while preserving invariants. Both paths enforce identity, quantity and accounting integrity; the historical-import path preserves verified source postings, while native posting applies the selected current Atlas rules. Do not interpret shared invariants as a requirement to recalculate source history through today's native rules.

## 12. Decisions and acceptance ownership

User-established requirements are a commercial Atlas product for multiple customers, preserved functionality, Flutter reuse, Solo simplicity/standalone/offline operation, and separation of collaboration from process complexity. Reusable migration is an optional adoption capability. Customer-specific dates, source snapshots, mappings, pilot scope and cutover decisions live in separate deployment plans. Exact crate layout, native bridge, decimal codec, initial valuation scope and hosting topology remain implementation choices. No delivery date or completion percentage is asserted.

The internal stock model is retained. Familiar accounting terminology, short workflows, careful sales/purchase returns and mixed positive/negative sales-order lines are product requirements. Detailed return valuation, credit-document representation and tax/localisation policies require explicit implementation decisions and independent examples before the affected path replaces verified behaviour. These are engineering/release decisions, not additional permission requests for this document update.

Stock closing adjustments must be visible as zero-quantity value entries in the stock ledger, with reproducible before-and-after values and links to original stock transactions and GL entries. Updating only GL, hiding the adjustment behind a latest balance, or overwriting original movement values is not an acceptable implementation of this requirement.

Engineering owns implementation evidence and regression results. Kevin as product owner owns commercial scope, reusable capability priorities and product release acceptance; domain reviewers check financial examples. The relevant customer's business/accounting owner accepts that customer's migration data and operational handover. Customer acceptance and product release acceptance are separate records. These are milestones for future implementation, not additional permission requests for preparing this document.

The architecture is accepted in practice when an ordinary Solo operator can still complete familiar tasks offline, Team users can perform supported shared operations consistently, supported upgrades reconcile and independent customer profiles use the same product build without customer-specific core changes. Migration-enabled deployments must additionally pass their declared source-data and handover checks.

## Source baseline

- Product positioning and preservation requirements established in this conversation: one commercial Atlas product, independent customer profiles, reusable adapters and separate customer delivery plans.
- User clarification on 31 December 2026: retain the internal stock model, use familiar accounting terms and simple workflows, treat sales/purchase returns carefully, and support negative return lines alongside positive lines on the same sales order.
- Further user requirement on 31 December 2026: show stock closing adjustments in the stock ledger, preserve before-and-after values, and link each adjustment to original transactions and GL entries. The numerical example is an illustrative Atlas design fixture, not a live customer ledger or a completed application test.
- Workflow terminology references reviewed for this revision: [ERPNext Purchase Receipt](https://docs.frappe.io/erpnext/purchase-receipt), [ERPNext Credit Note](https://docs.frappe.io/erpnext/credit-note), [ERPNext Purchase Return](https://docs.frappe.io/erpnext/purchase-return) and [Odoo inventory valuation](https://www.odoo.com/documentation/20.0/applications/finance/accounting/get_started/inventory_valuation.html). These illustrate separate business events and familiar terms; Atlas-specific return, costing and mixed-order requirements above are design decisions rather than assertions of identical behaviour in those products.
- Customer source evidence, dates, mappings and operational acceptance are maintained in separately controlled customer deployment plans. Those plans apply these shared contracts; their dates and acceptance are not product defaults.

- [Core architecture](https://github.com/KevinBusuttil/mercantis.core.flutter/blob/2ab94efb9e78b3e66b7229c002b30e70761f1bc4/ARCHITECTURE.md)
- [Team authority and offline POS policy](https://github.com/KevinBusuttil/mercantis.hub.flutter/blob/08a7b91108c3273cc142dd31c5944a9ed177ef5a/docs/team/TEAM_POSTING_AUTHORITY.md)
- [Backend posting schema](https://github.com/KevinBusuttil/neuradix-atlas-team-backend/blob/9778d33a0e4414bb389f26af1bfb027fb1b8f9dd/migrations/0002_postings.sql)
- [Backend stock costing](https://github.com/KevinBusuttil/neuradix-atlas-team-backend/blob/9778d33a0e4414bb389f26af1bfb027fb1b8f9dd/src/posting/stock.rs)
- [Current fulfilment conversion](https://github.com/KevinBusuttil/mercantis.hub.flutter/blob/08a7b91108c3273cc142dd31c5944a9ed177ef5a/lib/modules/selling/hub_document_conversion.dart)
- [Existing commercialisation sequence](https://github.com/KevinBusuttil/mercantis.hub.flutter/blob/08a7b91108c3273cc142dd31c5944a9ed177ef5a/docs/COMMERCIALISATION_IMPLEMENTATION_PLAN.md)
- [Frappe metadata reference](https://docs.frappe.io/framework/user/en/basics/doctypes)
- [PostgreSQL exact numeric types](https://www.postgresql.org/docs/current/datatype-numeric.html)

Source inspection occurred earlier in this conversation. The design above is a proposed evolution, not a claim that the new components already exist.

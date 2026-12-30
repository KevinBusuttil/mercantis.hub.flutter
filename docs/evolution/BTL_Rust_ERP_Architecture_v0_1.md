# Neuradix Atlas — architecture and product boundaries

Busuttil Technologies Limited · 30 December 2026 · Architecture revision 0.2

Status: target architecture and implementation requirements. This document replaces the initial independent-platform brief with an evolution of existing Atlas. No application changes or new acceptance results are claimed. The original filename is retained; the revision in this header identifies the design version.

Companion: `Neuradix_Atlas_Evolution_Implementation_Plan.md`. The earlier architecture review remains a dated assessment of the inspected code.

## 1. Product commitments

Evolve Neuradix Atlas into an independent Rust-based ERP foundation with Frappe-style metadata and selected AX-style transaction relationships. Preserve existing functionality and the current Flutter investment.

**Atlas Solo remains a simple, standalone application for a small business whose books are managed by one operator. It remains fully usable offline for its core business operations. Atlas Team adds shared working and central authority; advanced operational processes are optional.**

These are requirements for every phase:

1. Solo installs and operates as an ordinary local application. Core operation needs no backend, container, locally administered service, mandatory cloud account or online licence validation.
2. Solo can cold-start without a network and create, post, reverse and report on its supported transactions. Installed metadata, business rules and required reference data are local. Local printing/PDF creation, export, backup and restore remain available offline, subject to the selected device and local peripheral support.
3. Optional external services naturally require connectivity: sending email, online payments, remote synchronisation and hosted AI are examples. Their unavailability must not prevent local bookkeeping, reporting or recovery. A local save and an external delivery have separate statuses.
4. Existing working features stay available in their existing editions. This evolution does not move Solo features into Team, remove modules, force a new costing method or reduce supported currencies. Preserve existing custom fields, layouts, templates, imports, reports and exports.
5. The simple experience remains the default. Do not introduce extra obligatory screens, compulsory orders before invoices, warehouse stages, posting-profile setup or approvals into existing simple workflows.
6. Existing documents, balances, numbering, links and historical reports survive migration. Never silently rerun new accounting logic over previously posted history.
7. Solo retains local data ownership and a usable local recovery path. Team retains central posting authority and its separately defined offline POS confirmation behaviour.

“Preserve functionality” requires a baseline inventory. A feature name or UI button alone does not establish that a workflow is currently complete. Record each existing capability as working, limited, unfinished or not applicable; preserve working behaviour and track existing gaps explicitly.

## 2. Editions and process complexity are separate

| Concern | Solo | Team |
| --- | --- | --- |
| Operating model | One operator maintains a local book | Multiple authorised users share authoritative books |
| User interface | Existing Flutter interface and simple workspaces | Existing Flutter interface with shared working |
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

## 6. Hybrid data model and AX-inspired relationships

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
| General ledger and tax | Balanced vouchers, immutable entries, tax inputs/results and source links | Extend existing records rather than change names for resemblance to AX |
| Financial dimensions | Explicit valid values attached to posted entries | Extend existing cost-centre support when required |

The physical and financial date distinction must support goods received before billing and delivered before invoicing. Posting date and recorded timestamp answer different questions and are stored separately. Multiple receipts may fulfil one order line, and an invoice line may allocate quantities across multiple receipts. Repeated SKUs at different prices must remain distinguishable.

A typed record and its JSON snapshot are not independent writable sources of truth. Assign ownership by record/command; commit the authoritative record and its projection together. Generic CRUD cannot change posted monetary, quantity, tax or allocation facts. Readable SQL views expose a coherent transaction model for reporting.

Company-scoped foreign keys and commands prevent accidental cross-company links. Distinguish tenant/customer ownership from legal entities before supporting company groups. Database-per-tenant hosting remains an option; do not force an immediate hosting migration on existing installations.

## 7. Inventory and reporting behaviour

Separate physical tracking dimensions from valuation scope. An optional batch/status field must not silently change the cost pool. Preserve a book's existing valuation method and scope during migration; a deliberate change of method needs a separately defined conversion process.

For new costing flows, persist receipt layers, quantities consumed by each issue, subsequent value adjustments and their accounting effect. Define ordering for effective dates and backdated entries explicitly; insertion order alone is not a complete backdating policy. Preserve return-to-original-cost behaviour with source attribution.

The new proof scenario, excluding tax and extra charges, is:

| Event | On hand | Stock value | Cumulative cost of sales |
| --- | ---: | ---: | ---: |
| Receive 100 units at estimated €10 | 100 | €1,000 | €0 |
| Sell/deliver 60 units | 40 | €400 | €600 |
| Supplier invoice establishes €12 final unit cost | 40 | €480 | €720 |

The €200 variance is attributed as €80 to remaining inventory and €120 to issued stock. Quantity does not change. The invoice, receipt, issue, adjustment and vouchers remain traceable. Include partial invoices, returns, additional charges and period boundaries in the design, rather than assuming this simple example covers all cases.

Before enabling each new path, specify physical/financial negative-stock treatment, backdating, unpriced receipts, rounding residuals, closed-period adjustments and production dependencies. Preserve existing supported behaviour through compatibility routing until its replacement is verified. In particular, do not impose a new blanket stock prohibition that breaks the existing offline POS contract.

Financial corrections use explicit reversals or adjustments. Closed periods retain their recorded accounting basis; later supplier costs follow a declared current-period adjustment or authorised reopening policy. Version new costing algorithms and configurations so history remains explainable.

Contribution reporting distinguishes original posted cost, adjustments posted by a selected date and latest attributed cost. Customer/vendor outstanding reports use entry and settlement history effective at the cutoff, including later reversals, rather than today's open balance. Reports intended to reproduce what was known at an earlier time additionally use recorded-time cutoffs.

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

## 11. Implementation phases and release controls

| Phase | Result | Main architectural obligation |
| --- | --- | --- |
| P0 | Baseline and preservation catalogue | Account for every existing workflow and data contract |
| P1 | Typed decimal contracts and native feasibility | Prove exact representations and an embedded route without changing live books |
| P2 | Stable line identities and versioned relational storage | Explicit ownership, migrations and historical reconciliation |
| P3 | Stronger inventory/cost allocation | Traceable physical/financial links and value adjustments |
| P4 | Metadata authority and workflow profiles | Preserve simple defaults and enforce rules in the correct host |
| P5 | Incremental Solo shared-kernel adoption | Local atomic operations, offline parity and supported-device packaging |
| P6 | Integrated upgrade and edition-transition rehearsals | Preserve history, customisations, recovery and one posting authority |
| P7 | Device/customer acceptance and staged release | Evidence for actual installed use, not only code or CI results |

Detailed dependencies, work packages and acceptance evidence are in the companion plan. P4 contract/profile work can progress independently after P1; production cutover waits for its affected P2/P3 migrations and tests. Existing commercial pilot work can continue on a stable supported baseline while new architecture develops in isolated branches.

Use small reviewable changes and exact cross-repository pins. Run targeted checks for affected packages; financial, storage, sync and protocol changes require their relevant full regression/integration suites. Run platform builds/native integration when the bridge or packaging changes, and full candidate checks before release. Documentation-only changes do not need repeated device builds. Avoid duplicate CI runs on the same revision and record representative performance measurements before optimisation.

Normal posting should use current balances and durable allocations rather than repeatedly scan all history. Bulk migration should stage data, validate references in sets and commit bounded batches while preserving invariants. Separate semantic correctness from inefficient repeated validation; both online and bulk paths must produce the same business outcome.

## 12. Decisions and acceptance ownership

User-established requirements are the Atlas evolution, preserved functionality, Flutter reuse as the working direction, Solo simplicity/standalone/offline operation, and separation of collaboration from process complexity. Exact crate layout, native bridge, decimal codec, initial valuation scope, hosting topology and first pilot remain implementation choices to validate. No delivery date or completion percentage is asserted.

Engineering owns implementation evidence and regression results. The product owner owns business workflow choices and release acceptance; domain reviewers check financial examples. These are milestones for future implementation, not additional permission requests for preparing this document.

The architecture is accepted in practice only when an ordinary Solo operator can still complete familiar tasks entirely offline, a Team user can perform supported shared operations consistently, and both editions reconcile before and after the migration.

## Source baseline

- [Core architecture](https://github.com/KevinBusuttil/mercantis.core.flutter/blob/2ab94efb9e78b3e66b7229c002b30e70761f1bc4/ARCHITECTURE.md)
- [Team authority and offline POS policy](https://github.com/KevinBusuttil/mercantis.hub.flutter/blob/08a7b91108c3273cc142dd31c5944a9ed177ef5a/docs/team/TEAM_POSTING_AUTHORITY.md)
- [Backend posting schema](https://github.com/KevinBusuttil/neuradix-atlas-team-backend/blob/9778d33a0e4414bb389f26af1bfb027fb1b8f9dd/migrations/0002_postings.sql)
- [Backend stock costing](https://github.com/KevinBusuttil/neuradix-atlas-team-backend/blob/9778d33a0e4414bb389f26af1bfb027fb1b8f9dd/src/posting/stock.rs)
- [Current fulfilment conversion](https://github.com/KevinBusuttil/mercantis.hub.flutter/blob/08a7b91108c3273cc142dd31c5944a9ed177ef5a/lib/modules/selling/hub_document_conversion.dart)
- [Existing commercialisation sequence](https://github.com/KevinBusuttil/mercantis.hub.flutter/blob/08a7b91108c3273cc142dd31c5944a9ed177ef5a/docs/COMMERCIALISATION_IMPLEMENTATION_PLAN.md)
- [Frappe metadata reference](https://docs.frappe.io/framework/user/en/basics/doctypes)
- [PostgreSQL exact numeric types](https://www.postgresql.org/docs/current/datatype-numeric.html)

Source inspection occurred earlier in this conversation. The design above is a proposed evolution, not a claim that the new components already exist.

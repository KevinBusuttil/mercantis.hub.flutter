# Neuradix Atlas — architecture and product boundaries

Busuttil Technologies Limited · 31 December 2026 · Architecture revision 0.4

Status: target architecture and implementation requirements. This document replaces the initial independent-platform brief with an evolution of existing Atlas. No application changes or new acceptance results are claimed. The original filename is retained; the revision in this header identifies the design version.

Revision 0.4 requires physical cost, original financial cost and individual adjustment history internally, with simple default presentation and optional cost detail. It builds on revision 0.3's accounting, stock reconciliation and historical-import decisions and retains all functionality, edition and offline preservation commitments.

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
| Financial inventory update | Invoiced quantities allocated to physical movements, with their own dates, amounts and vouchers | Separate physical fulfilment, financial invoicing and cost-settlement state |
| Inventory value | Physical cost, original financial cost and individual dated adjustments per applicable movement/allocated quantity | Preserve original cost bases; derive current/as-of values and optional summaries from traceable history |
| Costing | Receipt layers and issue allocations with method/version provenance | Replace repeated history reconstruction incrementally |
| Reservations and balances | Commitments distinct from actual quantities; reconcilable current balances | Maintain transactionally and provide rebuild/reconciliation tools |
| Customer/supplier entries | Invoice/payment/adjustment entries linked to dated settlements | Existing shared party-transaction table may remain with stronger constraints |
| General ledger and tax | Balanced vouchers, immutable entries, tax inputs/results and source links | Extend existing records rather than change names for resemblance to AX |
| Financial dimensions | Explicit valid values attached to posted entries | Extend existing cost-centre support when required |

The physical and financial date distinction must support goods received before billing and delivered before invoicing. Posting date and recorded timestamp answer different questions and are stored separately. Multiple receipts may fulfil one order line, and an invoice line may allocate quantities across multiple receipts. Repeated SKUs at different prices must remain distinguishable.

A typed record and its JSON snapshot are not independent writable sources of truth. Assign ownership by record/command; commit the authoritative record and its projection together. Generic CRUD cannot change posted monetary, quantity, tax or allocation facts. Readable SQL views expose a coherent transaction model for reporting.

Company-scoped foreign keys and commands prevent accidental cross-company links. Distinguish tenant/customer ownership from legal entities before supporting company groups. Database-per-tenant hosting remains an option; do not force an immediate hosting migration on existing installations.

### 6.1 Physical movement, financial invoicing and cost settlement

Adopt AX-style separation of these economic events, with simple user journeys. They are separate facts even when one user action performs several of them:

- **Physical movement:** record what was received or delivered, when, where and against which source line. Change physical quantity once.
- **Financial invoicing:** allocate invoice quantities to the relevant receipt/delivery lines. Invoicing an already posted physical movement must not receive or issue that quantity again. Support partial quantities, multiple deliveries/receipts per invoice and repeated items without losing line identity. Model permitted invoice-before-movement flows explicitly; do not impose a new universal order of steps on existing supported workflows.
- **Cost settlement or adjustment:** retain the original value and record later dated adjustments against the affected receipt, issue or allocation. Financially invoiced does not necessarily mean finally costed. A later supplier charge or settlement must not require recreating the sale, changing physical quantity or overwriting its original posted cost.

Where the configured workflow uses interim accounting, support received-but-not-invoiced and delivered-but-not-invoiced balances. The invoice clears the **original interim amounts for its allocated quantities**, then records the applicable financial effects. Physical and financial costs can differ; preserve both and their explanation. A partial invoice must not reverse the entire receipt/delivery voucher. Rounding residuals must clear deterministically when the remaining quantity is invoiced. Corrections retain explicit links to the original postings and their reversals.

Use versioned posting policies for accounts, interim postings, revenue/expense recognition, tax timing and cost attribution. Invoice date alone is not a universal recognition rule. Preserve the policy and account identities used at posting. The selected FIFO/moving-average method and settlement cadence are separate from physical/financial event separation; copying AX's journal pattern alone does not reproduce its costs. Do not silently switch existing books to a new method or make manual periodic costing mandatory merely to resemble AX.

For a direct Solo sale, a single **Post** action may commit physical movement, invoicing and payment effects atomically, without an order, dispatch form or user-managed interim stage. A separated workflow retains its own events and vouchers. Equal dates or a net-zero interim balance do not authorise collapsing imported historical vouchers or losing their audit trail. The same calculation and posting rules must be available locally without a service dependency.

### 6.2 Mandatory internal cost history

Every applicable stock movement and financially allocated quantity must retain three distinct kinds of information. These are required domain facts, independent of whether the UI shows their details:

| Internal fact | Meaning | User-facing detail label |
| --- | --- | --- |
| Physical cost | Cost recorded at the physical receipt/issue, often provisional; retain the original amount used at that event | Cost at receipt/delivery |
| Original financial cost | Stock cost originally recorded on financial update; for a sale this is inventory/COGS cost, not sales revenue or the customer invoice total | Originally posted financial cost |
| Adjustment history | Individual later changes to the applicable cost basis, with source, date, allocation and accounting effect | Subsequent cost adjustments |

Financially updated does not mean paid or finally costed. Keep movement, invoice and cost-settlement states distinct. Retain the amount and its quantity, currency, policy version, source line and effective/recorded dates. Record whether each effect was actually posted to the GL and its voucher; a provisional management value must not be presented as a GL balance.

Store original facts and individual adjustment records durably. Each adjustment has an identity, signed amount, affected movement/quantity and cost basis, reason/source, effective posting date, recorded timestamp, policy version and voucher or explicit non-GL status. Corrections use linked reversal/correction records. Record how a provisional adjustment is cleared or absorbed at financial update so it is not counted again. A cumulative adjustment total may be cached, but cannot replace the underlying history or be an independently editable authority. Ordinary relational records are sufficient; reproducing AX's exact columns is not required.

Determine applicability from events, statuses and allocated quantities, never from whether an amount is non-zero. Zero is a valid cost; a stage that has not occurred or does not apply is explicitly distinguished. When physical and financial updates occur together, they can share the same operation/reference and amount without extra vouchers or user steps. Preserve the stage meanings.

Evaluate stages and allocated quantities as of the selected cutoff, not from today's invoice status. For a quantity financially updated by that cutoff, cost is its original financial cost plus the applicable adjustments posted through that cutoff. A view of what was known at an earlier time additionally filters recorded timestamps. For an uninvoiced quantity, use its applicable provisional basis. Never add the historical physical cost again for quantities already financially updated. Partial invoices require quantity-level allocation: original physical cost and the remaining uninvoiced physical balance are different measures. Write-downs/allowances remain separately identified so underlying cost and net carrying value reconcile.

**Reference examples:** assume one receipt, no issues, tax or write-downs, and fully attributable costs. Receive 100 units at provisional €10: original physical cost €1,000. Invoice all 100 at €12: original financial cost €1,200. A later valid cost adjustment of €100 produces adjusted cost €1,300; the earlier €1,000 remains history, not another asset. In a separate partial-invoice variant, only 40 units are invoiced at €12 and 60 remain at provisional €10: current cost is €480 + €600 = €1,080. The report must not add the entire original €1,000 to the €480. Add dated adjustment/reversal and genuine zero-cost cases to the acceptance evidence.

These facts must survive export, backup/restore and edition transitions. New typed paths must capture them; migration preserves every available source fact and explicitly labels unavailable legacy stages or allocation detail. Do not invent missing history, recalculate old postings or remove an existing usable workflow to manufacture completeness.

### 6.3 Simple presentation, optional detail

The normal cost view shows one clearly labelled current unit cost/value for its selected date and policy, with a provisional-cost indicator where relevant. Stock controllers primarily see quantities, availability and movement status; authorised users can open the cost history. CFO/accountant views additionally expose the provisional portion, original financial cost, dated adjustments and links to the GL reconciliation. Label any net carrying value after write-downs distinctly from underlying cost.

A **Cost history** detail view uses the labels above and shows source documents, quantities, dates, reasons and vouchers. It must distinguish original, as-of and latest attributed cost; a latest-cost analysis must not silently replace a closed-period financial report. Hiding detail is a presentation preference, separate from permissions: it must not disable capture, change calculations or remove authorised API/export/audit access.

Solo keeps its existing simple actions. Users do not enter three cost figures, create extra documents or run a manual close solely to populate history. Cost capture, calculation, history/report viewing, local export and recovery all execute offline with local storage and installed rules. No Team server, cloud account, recurring licence check or online costing service may become necessary. The same requirements apply to simple Team workflows, with existing server authority retained.

## 7. Inventory and reporting behaviour

### 7.1 Cost attribution and reporting dates

Separate physical tracking dimensions from valuation scope. An optional batch/status field must not silently change the cost pool. Preserve a book's existing valuation method and scope during migration; a deliberate change of method needs a separately defined conversion process.

For new costing flows, persist receipt layers, quantities consumed by each issue, subsequent value adjustments and their accounting effect. Define ordering for effective dates and backdated entries explicitly; insertion order alone is not a complete backdating policy. Preserve return-to-original-cost behaviour with source attribution.

For a new FIFO path with complete receipt-to-issue attribution, an open period, no tax/extra charges and a policy recognising COGS on the issue, the proof scenario is:

| Event | On hand | Stock value | Cumulative cost of sales |
| --- | ---: | ---: | ---: |
| Receive 100 units at estimated €10 | 100 | €1,000 | €0 |
| Sell/deliver 60 units | 40 | €400 | €600 |
| Supplier invoice establishes €12 final unit cost | 40 | €480 | €720 |

The €200 variance is attributed as €80 to remaining inventory and €120 to issued stock. Quantity does not change. The invoice, receipt, issue, adjustment and vouchers remain traceable. Include partial invoices, returns, additional charges and period boundaries in the design, rather than assuming this simple example covers all cases.

This example does not redefine existing moving-average treatment. Specify and test each method's allocation to inventory, cost of sales or a cost-variance account under its own policy. A later value change may affect expense even when no stock remains; an on-hand balance reset alone cannot reproduce that effect.

Before enabling each new path, specify physical/financial negative-stock treatment, backdating, unpriced receipts, rounding residuals, closed-period adjustments and production dependencies. Preserve existing supported behaviour through compatibility routing until its replacement is verified. In particular, do not impose a new blanket stock prohibition that breaks the existing offline POS contract.

Financial corrections use explicit reversals or adjustments. Closed periods retain their recorded accounting basis; later supplier costs follow a declared current-period adjustment or authorised reopening policy. Version new costing algorithms and configurations so history remains explainable.

Contribution reporting distinguishes original posted cost, adjustments posted by a selected date and latest attributed cost. Customer/vendor outstanding reports use entry and settlement history effective at the cutoff, including later reversals, rather than today's open balance. Reports intended to reproduce what was known at an earlier time additionally use recorded-time cutoffs.

### 7.2 Distinct stock reconciliation operations

Keep quantity reconciliation, valuation and reconciliation to the general ledger distinct. Use familiar business names and common navigation; separate accounting meanings do not require complicated screens.

| Operation | Business meaning | Quantity and accounting treatment |
| --- | --- | --- |
| Stock Count | Actual units differ from recorded units | Store the count observation and post the difference as a receipt/issue, valued under the applicable policy, with an identifiable stock gain/loss account and reason |
| Cost Adjustment | Recorded purchase/production/other eligible cost needs correction | No physical quantity change; link the value adjustment to source movements and apply the selected allocation policy to inventory and expenses |
| Stock Write-down | Goods remain but their recoverable value is lower | No physical quantity change; record a distinct expense and reduction in carrying value, directly or through a reconciled allowance |
| Period-end Review | Stock, estimates, costing and financial balances have been reviewed | Complete applicable costing work, reconcile reports, disclose unresolved estimates/exceptions and record a controlled close; this is not a stock count |
| Opening Stock / Migration | Approved balances and history are brought into Atlas | Preserve source quantities, values, supported cost layers and provenance; use reconciled opening/migration accounts without recording a fictitious physical gain/loss |

A normal count entry asks for quantity and reason. The engine values the difference; it does not ask the operator to replace the cost of all remaining stock. Preserve unaffected cost layers. Positive differences need a traceable valuation basis under the configured policy, including when there is no prior stock. An explicit cost correction or write-down remains a separate action even if initiated from the same workspace. Existing generic adjustment capabilities remain accessible through compatible, clearly classified operations; their history is retained.

Record the count's warehouse/dimension scope and observation cutoff. Movements during counting must be frozen for that scope or explicitly reconciled to the cutoff. Revalidate the baseline before posting and apply the difference once; never overwrite legitimate intervening movements with a stale counted balance. Subsequent corrections/backdating follow the declared policy and remain traceable.

**Count example:** 100 units recorded at a uniform applicable cost of €10, 98 counted and no intervening movements. Post a two-unit issue: debit stock shortages expense €20 and credit inventory €20. Remaining inventory is 98 units worth €980. This is a quantity loss, not a change to the unit cost. A separate price correction must not be netted into the loss explanation.

For ordinary inventories within IAS 2's cost/NRV measurement rule, a write-down is based on the lower of cost and net realisable value, not an arbitrary replacement with the latest purchase/selling price. Preserve underlying cost and the write-down separately. Any reversal follows the applicable policy and cannot raise carrying value above the cost that would otherwise apply. Sale or disposal must release the associated write-down/allowance so the same loss is not expensed twice. Support the selected accounting framework explicitly rather than assuming every industry uses this measurement rule.

### 7.3 CFO and accountant evidence

Provide a stock value roll-forward explaining opening carrying value, receipts, issues, transfers/production where relevant, count gains/losses, cost adjustments, write-downs/reversals and closing carrying value. Classify each effect once; transfers within the report's scope must not inflate net purchases or losses.

Reconcile inventory detail to the corresponding GL control accounts at the same legal entity, date, valuation scope and reporting basis. Show physical quantity, financial valuation, provisional costs, inventory in transit and received/delivered-but-not-invoiced components where applicable. Map each component to its proper inventory or clearing account; do not assume one stock account should equal every physical-stock valuation report. Reconcile write-down allowances as well as gross cost. Include cost-of-sales adjustments on fully sold items.

Each adjustment exposes source documents/lines, reason, quantity/value before and after, effective date, recorded timestamp, accounting policy, debit/credit accounts, actor and applicable review status. Explain an unresolved difference as an exception; do not generate an unexplained balancing journal merely to make reports agree. Posting to stock control accounts outside the inventory process must be constrained and separately visible in reconciliation.

Solo's ordinary count journey is **Count Stock → Review Difference → Post**. Installed policies and all supported calculations, reports, period review, local output and recovery work offline. Provide account defaults and an understandable posting preview; do not require a separate approver, server, compulsory order/dispatch steps or a manual inventory-close batch to continue ordinary Solo work. Team can enable approval roles and advanced controls without changing the meanings above. Closing a period remains an explicit accounting control; unresolved estimates follow a disclosed policy, not silent historical recalculation.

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

### 10.1 Historical import and migration efficiency

Provide a dedicated historical import path for approved source facts. Import business documents together with their vouchers, stock events, cost adjustments, party/tax entries and settlements; do not replay every historic invoice through today's pricing, tax or costing engine. Original posted cost and subsequent close/recalculation adjustments remain separate. Preserve physical/financial dates, original numbers and deterministic source identifiers. Missing source detail remains labelled legacy provenance; never invent allocations to claim exact compatibility.

This is a constrained import command, not unrestricted table loading. Stage and validate relationships, company scope, balanced vouchers, uniqueness, quantities, amounts, subledger/control-account mappings and declared source exceptions. Preserve enough reconciled remaining layers and open relationships to support later payment, return, reversal and cost-adjustment operations. Opening-only and full-history imports are distinct modes; do not double-count opening balances plus the same historical movements.

Use set-based validation and bounded transactions with durable checkpoints, source-snapshot identity and idempotent retry keys. Reconcile by company/account/period, party, tax and stock position, including interim accounts, original and adjusted COGS, and zero-on-hand items with cost adjustments. Validate critical line relationships as well as totals. Retain exception detail without repeating expensive checks for every already-classified standard case.

An imported inventory-close valuation adjustment is not a physical stock count. Source-like relationships reduce transformation work, but throughput also depends on extraction, storage and validation. Benchmark end-to-end reconciled business documents/vouchers per hour alongside ledger rows, workload shape, hardware, phase timings and recovery cost; do not promise a migration duration from data-model similarity alone. These Atlas requirements do not change the separately agreed AX-to-ERPNext migration treatment.

## 11. Implementation phases and release controls

| Phase | Result | Main architectural obligation |
| --- | --- | --- |
| P0 | Baseline and preservation catalogue | Account for existing workflows, accounting/stock cases and measurable migration baselines without changing behaviour |
| P1 | Typed decimal contracts and native feasibility | Prove exact representations and an embedded route without changing live books |
| P2 | Stable line identities and versioned relational storage | Explicit ownership, migrations and historical reconciliation |
| P3 | Inventory lifecycle, costing and reconciliation | Traceable physical/financial postings, distinct stock operations and accountant-readable controls |
| P4 | Metadata authority and workflow profiles | Preserve simple defaults and enforce rules in the correct host |
| P5 | Incremental Solo shared-kernel adoption | Local atomic operations, offline parity and supported-device packaging |
| P6 | Historical import, upgrade and edition-transition rehearsals | Preserve operational history, customisations, recovery and one posting authority |
| P7 | Device/customer acceptance and staged release | Evidence for actual installed use, not only code or CI results |

Detailed dependencies, work packages and acceptance evidence are in the companion plan. P4 contract/profile work can progress independently after P1; production cutover waits for its affected P2/P3 migrations and tests. Existing commercial pilot work can continue on a stable supported baseline while new architecture develops in isolated branches.

Use small reviewable changes and exact cross-repository pins. Run targeted checks for affected packages; financial, storage, sync and protocol changes require their relevant full regression/integration suites. Run platform builds/native integration when the bridge or packaging changes, and full candidate checks before release. Documentation-only changes do not need repeated device builds. Avoid duplicate CI runs on the same revision and record representative performance measurements before optimisation.

Normal posting should use current balances and durable allocations rather than repeatedly scan all history. Bulk paths should stage data, validate references in sets and commit bounded batches while preserving invariants. Bulk execution of current business commands must match individual command results. Historical import instead preserves approved source facts under section 10.1; it must not recalculate them to match today's posting engine.

## 12. Decisions and acceptance ownership

User-established requirements are the Atlas evolution, preserved functionality, Flutter reuse as the working direction, Solo simplicity/standalone/offline operation, and separation of collaboration from process complexity. Exact crate layout, native bridge, decimal codec, initial valuation scope, hosting topology and first pilot remain implementation choices to validate. No delivery date or completion percentage is asserted.

The accounting decisions adopted in revision 0.3 remain in force. Revision 0.4 additionally makes the three-part cost history in section 6.2 mandatory internally and its detailed display optional under section 6.3. Detailed posting templates and settlement cadence must be specified per policy without altering existing books implicitly. P0 records actual behaviour and gaps; it does not implement these new rules.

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

## Accounting references

These sources inform the concepts; Atlas's requirements above are design decisions, not claims of complete AX or ERPNext compatibility. The Microsoft pages describe current Dynamics 365 behaviour rather than verifying every AX 2012 configuration.

- [Dynamics sales-order posting and interim reversals](https://learn.microsoft.com/en-us/dynamics365/finance/general-ledger/sales-order-posting)
- [Dynamics counting and inventory posting](https://learn.microsoft.com/en-us/dynamics365/finance/general-ledger/inventory-posting)
- [Dynamics inventory close and adjustments](https://learn.microsoft.com/en-us/dynamics365/supply-chain/cost-management/inventory-close)
- [ERPNext Stock Reconciliation](https://docs.frappe.io/erpnext/stock-reconciliation)
- [IAS 2 inventory measurement overview](https://www.ifrs.org/issued-standards/list-of-standards/ias-2-inventories/)

# Neuradix Atlas — phased evolution plan

31 December 2026 · Plan revision 1.7 · Status: phased programme; consolidation evidence tracked separately

Companion to **BTL_Rust_ERP_Architecture_v0_1.md**, internal architecture revision 0.9. The filename is retained for continuity. Core/Hub source is consolidated into the Solo and Team Flutter applications while the existing Team backend continues. The canonical plan is maintained in `KevinBusuttil/neuradix.atlas.solo.flutter`, with an identical versioned Team copy.

Revision 1.2 positions this as the commercial product roadmap for multiple independent customers. It keeps reusable historical-import and adapter capabilities in the product, while customer dates, mappings, pilots and cutover workstreams move to separate deployment plans. Existing Solo/Team, offline, preservation and CI requirements remain applicable. No implementation or migration acceptance is claimed by this document update.

Revision 1.3 turns familiar accounting terminology, simple workflows, sales/purchase return controls and mixed positive/negative sales-order lines into explicit work packages and acceptance cases. The stock transaction model remains internal and unchanged in principle. Architecture sections 2.1–2.2, 6.2–6.3 and 7.1 govern the new contracts. The numeric examples and scenarios below are expected outcomes for future verification, not executed tests.

Revision 1.4 adds explicit stock-ledger closing adjustments, before-and-after comparisons, original-transaction/GL traceability and historical-report/recovery checks. Architecture section 7.2 governs this requirement. New work packages P2.6, P3.7, P4.8 and P6.6 deliver it, with fixture N5 and cases C01–C10 below. This update changes the specification, not application code or implementation status.

Revision 1.5 makes Solo's independent use by an owner without finance knowledge an explicit acceptance requirement. Architecture section 2.3 governs P0.7, P4.9, P4.10 and P7.5 below. It adds owner usability and accountant-handover evidence without claiming implementation, repository consolidation or completed user tests.

Revision 1.6 adds M0: source consolidation into `neuradix.atlas.solo.flutter` and `neuradix.atlas.team.flutter`, each a complete single-package Flutter application with a distinct interface. `CONSOLIDATION_STATUS.md` records implementation and test evidence. M0 does not imply completion of P0's full preservation baseline, the Rust migration, financial enhancements or layperson usability acceptance.

Revision 1.7 applies the product owner's Team-first priority. Team delivery proceeds through its applicable dependencies and release gates; Solo-only implementation and user acceptance are deferred without removing their requirements.

## 1. Outcome and product guarantees

Deliver **Neuradix Atlas as a commercial ERP product for multiple independent customer organisations**, with a stronger Rust business core and durable transaction relationships while preserving existing functionality and data. Solo remains a simple, standalone application for a person managing a small business. Team adds shared working and central posting authority; it can retain the same simple workflow. Customers can adopt a fresh Atlas book or use a qualified migration adapter.

These requirements apply to every phase:

- **Solo's primary user has no assumed finance or bookkeeping knowledge.** They understand their business and leave accounting work to their accountant. Standard setup, ordinary supported tasks, corrections and report preparation must be understandable and executable without finance training or a finance person's intervention. The system derives accounting entries from business actions. Accountant review is a separate activity, not a condition for operating Solo.
- **Solo works without a backend, container, cloud account, online subscription check, online licence validation or recurring connection.** After installing the application, users can create a book and perform supported local work while disconnected. Installed metadata, business rules and print assets are local.
- **Offline work includes existing supported sales, purchases, payments, stock, accounting, reporting, printing through an available local/OS print route, file import/export and local backup/restore.** Online email delivery, payment providers, commerce feeds or remote AI may require a connection, but their unavailability cannot block local bookkeeping. Preserve existing local processing alternatives.
- **Keep existing Solo capabilities in Solo.** Simpler defaults may hide optional tools from everyday navigation, but users retain access to their installed features and customisations. Joining Team does not require adopting advanced ERP processes.
- **Preserve Team's authority model.** Drafts may be local; official shared postings require the server, with the existing specifically defined offline POS confirmation exception. Ordinary invoices must not accidentally acquire offline posting authority.
- **Preserve existing supported costing methods, currencies, units and workflows.** The EUR/FIFO example below is a proof case, not a reduction of moving-average or supported foreign-currency functionality.
- **Do not silently rederive posted history.** Existing balances, original document numbers, custom fields and historical reporting bases survive an upgrade. Known defects are documented separately and corrected explicitly, not concealed by a migration.
- **Keep internal stock stages out of ordinary user decisions.** Use goods receipts, deliveries, invoices, customer/supplier credit notes, cost adjustments and payments. A receipt may already affect the ledger; avoid implying that only an invoice is financial. Preserve the active accounting policy while improving wording.
- **Preserve mixed sales orders.** One sales order can contain positive sale quantities and negative customer-return quantities, including the same item. Maintain gross line effects, source references and independent progress even when the order nets to zero. Do not require separate orders to represent an exchange.
- **A return must not duplicate stock, credit or cash.** Goods return, credit and refund/allocation are independent linked effects; a simple combined action is permitted. Preserve existing supported return behaviours until their replacement passes the relevant cases below.
- **Show closing cost adjustments in the stock ledger.** Post dated zero-quantity value entries with original-transaction and GL links; preserve original movement values and show before/adjustment/after totals. Closing cannot repost costs already allocated, and this visibility requirement does not make monthly closing compulsory for simple workflows.

Preservation means retaining verified functionality and documenting pre-existing limitations. A screen or planned feature is not automatically a working capability. Currently unrouted Team automation and other recorded gaps stay visible until implemented and tested; this plan must not claim them complete.

The reusable migration outcome is a normal Atlas book with a reconciled opening and transaction-level history over a configured period. Historical source postings retain their recorded results and dated adjustments; ordinary Atlas commands calculate subsequent live activity. The importer supports continuation from imported receipts, issues, invoices and open orders. An inquiry archive or matching grand totals alone does not satisfy this capability.

### 1.1 Product and customer delivery boundaries

| Scope | Implementation responsibility |
| --- | --- |
| Shared product | Domain model, accounting/stock invariants, documents, reports, metadata, permissions, upgrade/recovery and supported Solo/Team operation |
| Optional product capabilities | Reusable workflows and policies enabled through documented profiles without complicating simple defaults |
| Source adapters | Source extraction, source-table/status interpretation and canonical mapping; outside the calculation kernel |
| Customer profiles/extensions | Customer accounts/dimensions, dates, custom rules, layouts and integrations; versioned and scoped to the installation/book |
| Customer migration plans | Source baseline, detailed mappings, dated opening/pilot, data reconciliation, local workflow gaps and operational handover |

Use the same supported product build across customers. Core commands and schemas must not branch on a customer name, source database, account code or fixed opening date. General needs belong in shared capabilities; individual variations use configuration or a tested extension. Do not create a customer fork or introduce a general plugin-runtime rewrite simply to enforce this boundary.

Commercial delivery includes repeatable installation/onboarding, supported configuration, upgrades, local/server recovery, documentation and support diagnostics. Test independent profiles with different identities, policies and mappings, including a fresh book without a source adapter. Synthetic profiles establish portability without requiring another live customer before engineering can proceed. Customer data and mappings stay out of distributed defaults and general test assets; use synthetic or authorised anonymised fixtures. Product release acceptance and customer deployment acceptance have separate owners and evidence.

## 2. Baseline, ownership and sequencing

The source review used Core `2ab94ef`, Hub `08a7b91` and Team backend `9778d33`, with current-main evidence from 5 November 2026. Reverify branch heads and the hub's pinned dependencies at P0. The review did not execute new tests or establish production readiness.

| Phase | Main outcome | Prerequisite | Likely implementation location |
| --- | --- | --- | --- |
| M0 | Integrate Core/Hub source, separate edition interfaces and preserve common lineage | Source/pin inventory and scoped regression checks | Both new Flutter repositories; legacy repositories retained |
| P0 | Preservation baseline, compatibility and product/adoption boundaries | None | All three repositories, release evidence and capability/adapter contracts |
| P1 | Typed decimal domain boundary and embedded Rust feasibility | P0 | Backend Rust library, Core bridge spike, shared fixtures |
| P2 | Stable identities, storage migration and historical-import contracts | P1 contracts | Core SQLite, backend PostgreSQL, Hub conversions/import adapters |
| P3 | Inventory allocations, returns, mixed-order effects, visible closing adjustments and legacy continuity | P2 | Rust domain, storage adapters, Hub stock workflows |
| P4 | Familiar accounting language, simple workflows, ledger before/after views and metadata authority | P1 contracts; P2 for integrated persistence | Core metadata/UI, Hub, backend |
| P5 | Incremental Solo adoption of shared Rust components | P1/P2; each component's P3/P4 rules ready | Core local host and Hub |
| P6 | Integrated upgrade, recovery, source handover and Solo-to-Team rehearsals | P3/P4/P5 as applicable to the release's declared scope | All repositories |
| P7 | Device, pilot and staged release acceptance | P6 | Release packages and operational evidence |

P4 schema/profile design can proceed alongside P2/P3. P5 can adopt a proven component before every advanced Team capability exists; its cutover gate is component-specific. Migration and recovery tests begin with P1/P2 and accumulate through P6. Existing support and commercial-pilot work need not wait for the full evolution programme.

P0–P7 is the commercial product roadmap. Section 11 defines reusable migration qualification across those phases. Customer delivery plans depend on the relevant product capabilities and contain their own source profiling, data loads, pilot and handover packages. A bounded importer can be proved on Team before every P5 Solo component is ported; Solo import support requires evidence on the local host before it is advertised. General releases follow their declared scope and do not automatically wait for any one customer migration.

Kevin owns product boundaries, reusable capability priorities, costing-policy decisions and product release acceptance. Engineering owns implementation evidence. An independent reviewer checks financial invariants and recovery; operators/accountants validate declared business scenarios. Each customer's business/accounting owner separately accepts its migration data and operational handover. Where one person performs several roles, record that fact and obtain a second review for financial cutovers.

### 2.0 Current execution order — Team first

Follow the [Team delivery plan](../team/TEAM_FIRST_DELIVERY_PLAN.md). Refresh the
Team-relevant P0 evidence in the consolidated Team app and pinned backend first,
then address the earliest unblocked Team RC/GA gap. Commercial milestone order is
M3 (Team RC), then M4 (Team 1.0); M1/M2 (Solo RC/GA) are deferred. Keep the IDs.

For an evolution capability selected for Team, preserve its actual dependency
chain: Team/shared P0 → applicable P1 contracts → P2/P3/P4 implementation →
Team P6 recovery/upgrade → Team P7 acceptance. The full evolution programme is
not a prerequisite for commercial work on the stable current implementation.

Solo-only P0.7, P4.9/P4.10, P5 and P7.5 work waits. P1.3 native embedding and
Solo-specific storage/recovery ports wait unless a shared change needs that
evidence; retain embedded-compatible contracts and the working Solo engine.
Do not apply a global P1/P0 exit label to block Team solely on those deferred
Solo deliverables. Record Team-scoped readiness and full-program completion
separately. No shared correctness, Team integration or data-preservation gate
is waived. Team reports, exports and role-appropriate usability remain required.

Port changes to existing common Flutter source and fixtures to both repositories
with relevant regression checks. Team backend-only implementation and rollout
need not wait for a Solo release. Preserve current local/offline behaviour;
future Solo feature claims require local evidence. Solo's no-finance-user rule
remains mandatory when its delivery work resumes.

### 2.1 M0 — Core/Hub consolidation and edition interfaces

1. Record Core/Hub revisions, actual dependency pins, licenses, data identities and tests. Preserve both Git histories and existing fixtures. Compare the selected Core package source with Hub's pinned revision before importing it.
2. Produce one app package per new repository: move engine/UI source inside `lib/platform`, rewrite imports, merge dependencies and regenerate the lockfile. Carry Core tests into the app suite. Remove runtime Core Git dependencies and the redundant development shell.
3. Implement distinct edition startup, home/navigation and language. Solo defaults to owner tasks and understandable setup. Team exposes business/finance workspaces with its existing server authority; a missing Team session cannot enable local official posting. Preserve supported features and Owner/Accountant choices.
4. Assign separate platform identifiers and display names. Preserve document, manifest and schema identities and backup formats. Document transfer from the original app, separate storage and the native/signing/device checks still required. Consolidation does not modify live books or publish store releases.
5. Keep shared engine, financial, schema and contract code aligned through paired changes, common tests and `tool/check_shared_sources.py`. Edition UI differences are deliberate. Keep shared plan copies identical.
6. Run analysis, existing Core/Hub regression tests, edition UI tests and offline/authority checks. Run affected platform and Team integration checks where supported, recording unavailable checks. Normal CI uses one Linux validation path; native/release and full backend suites run when their changes require them.

**M0 evidence:** `tool/source_baseline.json`, common merge history, `CONSOLIDATION_STATUS.md`, current test results and declared gaps. This is a structural and initial-interface checkpoint. Full owner usability with non-finance users, complete accountant-handover period coverage, platform distribution and P1–P7 remain separately tracked.

After M0, references below to Core mean the integrated `lib/platform/core` / `lib/platform/core_ui` source in both apps. Hub means their preserved ERP modules, workflows and reports. The Team backend remains the existing Rust service. Historical review hashes are source evidence, not current release pins. Apply later work packages to both affected editions rather than maintaining new functionality exclusively in a legacy repository.

## 3. P0 — preserve the working product

**Work packages**

- **P0.1 Inventory:** enumerate existing routes, commands, module registrations, reports, integrations, customisation tools and backup formats. Record Solo and Team separately, including optional and specialised modules. Use code and execution evidence, not the README alone.
- **P0.2 Reference books:** prepare synthetic and authorised anonymised books covering each supported workflow. Capture documents, posted entries, open balances, stock layers/balances, tax totals, numbering state, attachments and metadata versions at fixed cutoffs.
- **P0.3 Compatibility:** record API, schema, shared-fixture and pinned-package versions. Map affected files and define how implementation will coexist with the current release. Link existing commercialisation gates instead of duplicating contradictory status lists.
- **P0.4 Adoption contract:** define the source-neutral migration profile, opening/history boundaries, expected-report basis, source identity/precision requirements, dependency coverage and adapter capability matrix. Use synthetic source packages while customer projects obtain their own authorised snapshots; do not make a particular customer's dataset a prerequisite for all product work.
- **P0.5 Product boundary map:** classify requirements as shared core, configurable capability, source adapter or customer extension. Define independent book/profile fixtures and confirm that no customer identity, account mapping or opening date is embedded in core behaviour.
- **P0.6 Language and return baseline:** inventory the current labels, receipt/invoice/payment journeys, sales/purchase returns, price credits, refunds and mixed-sign sales orders. Capture original-source selection, positive/negative line handling, partial progress, cost/credit behaviour, legal/fiscal document representation and known limitations by edition/channel. Prepare a business vocabulary from architecture section 2.1 and identify which existing paths must be preserved while new ones are qualified.

- **P0.7 Owner usability baseline:** observe representative users without finance training attempting standard setup, invoicing, receipts, bills/expenses, payments, corrections and accountant-report preparation using only the app's guidance. Record required accounting knowledge, assistance requests, confusing labels and unnecessary choices. Inventory the reports and supporting records needed by the accountant separately. Preserve working features while explicitly tracking existing usability gaps.

P0.2 also retains [ACC-01–ACC-09 and their accounting controls](ACCOUNTING_BASELINE_CASES.md). Classify R01–R15, M01–M06 and C01–C10 with numeric fixtures N1–N5 as observed baseline, independently calculated expectation and future gap. P0.6 captures the labels and workflows; unsupported closing/return targets remain unimplemented. Record the accounting, return and closing findings in `ACCOUNTING_AND_STOCK_BASELINE.md`; record measured existing-path performance or explicit unavailability in `PERFORMANCE_BASELINE.md`.

**Priority scope:** establish Team-relevant execution evidence first and retain Solo preservation/compatibility checks for shared code. Solo-only observations may be recorded as deferred under section 2.0; this permits a Team-scoped baseline, not a claim that the full P0 exit below is complete.

**Outputs:** a feature-preservation matrix, reference datasets, expected reports, current-version manifest, capability/extension map, owner-usability findings and a short decision log. Each feature row has edition, entry point, current evidence, known limitation, owning component, replacement work package and acceptance case.

**Exit:** every discovered current feature is classified; representative supported flows run on the baseline; existing failures are distinguished from regressions. Record a Solo walkthrough's required setup, fields and actions so later work can demonstrate that normal operation has not become more complicated. No migration starts with unidentified posted-data formats.

## 4. P1 — domain contracts, decimals and local feasibility

**Work packages**

- **P1.1 Typed boundary:** introduce explicit command types for one bounded flow, beginning with amounts and payment allocation. Separate parsing/validation, deterministic domain calculation and persistence. Define a posting plan with version preconditions; the host checks mutable state and commits it atomically. Retain the current public command shape through an adapter where practical.
- **P1.2 Numeric contract:** define money, price, quantity, percentage and exchange-rate types, scales, maximums, overflow behaviour and rounding points. Specify decimal strings or an equivalent lossless wire representation. PostgreSQL uses appropriate `NUMERIC` columns. SQLite uses an exact scaled-integer or canonical-text codec selected per field; no `REAL` coercion or floating-point SQL aggregation may reintroduce error. Exact calculations and report reductions use verified arithmetic.
- **P1.3 Embedded proof:** package a small Rust calculation component inside Flutter on the existing platform targets. Demonstrate local invocation, error handling, startup, process restart, binary packaging and offline execution. No sidecar server or network request is permitted. Select and pin the bridge only after this evidence.
- **P1.4 Return command contract:** define direction-aware goods-return, credit/allowance and refund/allocation intents, their source references, remaining-quantity/value preconditions and preview effects. Distinguish an order/request from a posted movement. Specify how one guided action composes effects atomically, while separate-day actions reference existing effects. Preserve compatible wire formats; a public label change does not rename stored fields or rewrite history. Implement these commands in the bounded P3 packages, not as a prerequisite to the first P1 calculation spike.

**Outputs:** domain and numeric specifications, a reusable Rust library with a bounded interface, compatibility fixtures and native-build evidence. Keep its packaging within the existing project structure unless a separate package repository is justified by dependency needs.

**Exit:** independent expected cases cover currency rounding, negative amounts, partial settlements, large values, UOM precision and invalid input. Old/new agreement is checked, but matching an old error is not acceptance. Baseline scenarios remain available through the existing engine while the new component is unselected.

**Float migration rule:** design a canonical conversion using stored source values, existing posted amounts and their documented rounding policy. Archive original values and report differences. A blanket SQL cast or fresh invoice recalculation is insufficient. Unexplained differences stop that book's migration and produce a reconcilable exception report.

## 5. P2 — transaction identity and storage evolution

**Work packages**

- **P2.1 Relationships:** add stable internal IDs for document lines and explicit order-to-fulfilment and fulfilment-to-invoice quantity allocations. Preserve business numbers separately. Support repeated items, partial quantities and several receipts/deliveries represented on one invoice. Replace item-total matching where it loses source-line identity.
- **P2.2 Hybrid schema:** retain flexible drafts, custom fields and posted document snapshots. Add relational economic facts and foreign keys, with company consistency. Reuse existing GL, party, tax and settlement structures where their meaning fits. Define one authoritative owner for each fact and derive snapshots/projections within the same transaction.
- **P2.3 Migration:** implement staged, versioned schema/data conversion for PostgreSQL and SQLite. Use explicit legacy-ID maps, resumable checkpoints, preflight storage checks and a compatible backup. Preserve attachments, custom definitions, numbering/recovery state and report cutoffs.
- **P2.4 Historical-import contracts:** implement the canonical package schema, source-ID/event maps, migration generation, staged validation, import command and posting-ownership rules. Keep opening, reference-only and period events distinct. Preserve exact source values and identifiers, including 64-bit IDs; the existing Atlas float-conversion rule is not a reason to convert exact imported data through floats. Map source GL/tax/party effects once without duplicate postings from imported documents. Keep extraction and source semantics in adapters and customer mappings in versioned profiles.
- **P2.5 Return and mixed-line relationships:** persist stable signed order-line identity, goods-return allocations to original movements, credit allocations to invoice lines, value-only allowance identity, refund/payment allocations and a related-operation identity. Track separate gross ordered, delivered/received, returned, billed and credited quantities/values. Model effective reversals without overwriting original facts. Preserve entered and stock UOM conversions, serial/batch identity and cost lineage. Define the authoritative party-entry owner for mixed signed invoices versus linked invoice/credit documents; do not generate both for one credit effect. Preserve signed lines and unfinished return/credit/refund work in import and upgrade maps.
- **P2.6 Closing and ledger lineage:** implement the architecture 7.2 fields in existing canonical value/ledger structures where suitable. Persist zero-quantity signed value effects, original movement/origin-line IDs, source cost documents, closing run/batch identity, posting and recorded dates, policy and reversal links. Relate value entries to exact GL entry IDs through explicit amount allocations, including consolidated vouchers. Preserve a consistent comparison checkpoint/manifest and source versions. Define original/prior/before/run-delta/after projections without storing another independently writable balance or adding summaries as postings.

**Outputs:** schema migrations, mapping specifications, migration preview/reconciliation and adapters for existing clients/reports.

**Exit:** reference books reconcile before/after by company, account, party, stock position and tax category. Repeated-item lines retain the correct price and source allocation, including opposite signs and different original invoices. A zero-net order retains both gross sides. Interrupt conversion at defined checkpoints and resume without duplicated records. Unresolvable historical line links remain labelled legacy provenance; do not fabricate precision absent from source data.

**Cutover:** add and backfill first, reconcile, then switch the writer for the selected book/component. Shadow calculation is read-only. Do not have both engines post independently or allow both the JSON snapshot and typed record to be edited as authorities. Retain compatibility data until the documented retention and upgrade conditions are met.

## 6. P3 — inventory and cost traceability

**Work packages**

- **P3.1 Quantity model:** implement enabled physical dimensions and explicit reservations. Defaults preserve the simple existing item/warehouse workflow. Optional batch, serial, location and status controls appear only for workflows using them. Keep physical tracking separate from valuation scope.
- **P3.2 Valuation:** persist receipt layers, issue allocations and dated value-only adjustments. Preserve existing FIFO and moving-average behaviour under explicit policy versions. Retain source links for transfers, production consumption/output and returns where already supported. Define backdating, negative stock, partial invoicing and closed-period treatment before changing those behaviours.
- **P3.3 Accounting linkage:** for the specified actual-cost flow, allocate supplier invoice/charge differences between remaining inventory and quantities already issued, with matching GL entries. Invoiced cost is not necessarily final cost. Preserve other supported methods and declare their return/variance treatment explicitly. Extend as-of stock/Contribution views to distinguish original posting cost, adjustments effective by a cutoff and latest attributed cost.
- **P3.4 Legacy continuity:** implement stage/recognition quantity effects, original UOM snapshots, source receipt age, cross-period return/cost links, transfer/WIP dependencies and tested compatibility adapters. Preserve recorded source postings during import; prove native follow-on actions on a separate restored test copy. Availability, return-dimension and charge-allocation variations use reusable policies or scoped extensions, with evidence for each declared workflow.
- **P3.5 Returns and mixed orders:** implement architecture sections 6.2–6.3 for sales/purchase returns before or after invoicing, credit-before-goods, price-only allowances, paid/part-paid documents and exchanges. Validate independent cumulative goods and credit limits atomically, including different retry keys and concurrent combined/separate paths. Route positive order lines to deliveries and negative lines to customer-return receipts/credits without item-level netting. Expected returns cannot supply stock before confirmation. Keep disposition, source cost, commercial credit, tax and settlement distinct. Reuse existing supported refund services; do not add a new payment provider solely for this package.
- **P3.6 Return costing and correction:** implement source-attributed sales return cost and each supported purchase-return valuation/variance policy, including later costs after a return or replacement. Define price allowances versus returned-quantity credits, nonrecoverable landed costs/restocking charges, currency/rounding and period treatment. Check downstream credits, refunds, reissues and cost adjustments before reversing a return. Preserve the original events and produce explicit compensating effects. Implement and independently reconcile fixtures N1–N4 and the applicable R/M cases below.
- **P3.7 Visible stock closing:** create append-only value entries and their GL effects for the remaining cost differences under the active policy. Keep original movement quantities/values unchanged and exclude already allocated invoice/landed-cost/previous-close amounts, including when a new run ID is used. Commit each dependency-complete adjustment batch, its GL links and checkpoint atomically; preserve current authoritative locking and bounded processing. A run with no differences creates no artificial entries. Implement dated correction/reversal, source-version revalidation and restart without duplicates; mark a multi-batch run completed only after its required effects reconcile. Qualify fixture N5 and C01–C10 for each affected host/method.

**Retained accounting scope:** P2.2 preserves original receipt/delivery cost, original invoiced stock cost and each dated adjustment; P3.1–P3.3 retain the distinct count, cost-adjustment and write-down controls in [the accounting baseline](ACCOUNTING_BASELINE_CASES.md). P4.6–P4.8 expose their familiar actions, optional cost detail and reconciliation, and P5/P6 preserve them offline and through recovery. These requirements are not replaced by the new return work packages.

**Outputs:** inventory schema and services, policy decisions, reconciled reporting views and an explanation of each cost adjustment. A source-system periodic close is not automatically a required Atlas process. Declare the new policy and how legacy layers are brought forward.

**Exit scenarios**

1. Receive 100 units at provisional €10, issue 60, then invoice the receipt at €12: 40 units remain worth €480; cumulative COGS is €720. The €80/€120 allocation and its vouchers are traceable. Assume an open period and no VAT/other charges for this isolated case.
2. Repeat with moving average, existing supported currencies/UOMs, multiple receipt layers, partial invoices, repeated SKU lines and returned quantities. Each case has an independently calculated expected result.
3. Post a late cost change affecting a closed period under the selected policy. Original reported history remains reproducible; an authorised reopening or later adjustment is explicit.
4. Concurrent sales/reservations cannot double-consume the same available quantity; rollback leaves no partial stock/accounting effect. Preserve the separately defined Team offline POS shortfall handling.
5. Ledger valuations reconcile to control accounts at agreed cutoffs. Measure representative busy-item history and document why the new approach meets the workload without unnecessary global replay.
6. Before issues, receive 100 at provisional €10 and invoice 40 at €12: quantity stays 100 and value is €1,080. Fully invoice at €12 and add a €100 capitalisable charge: value is €1,300, not €2,300. Source receipt, recognition and adjustment dates remain distinguishable.
7. Imported opening and period history pass the reusable migration cases in section 11. New native postings against imported origins work without recalculating the entire historical window or changing its recorded accounting basis.
8. The affected return path passes the applicable R01–R15 and M01–M06 cases below, with no duplicate movement, credit or refund and no unexplained clearing balance. Existing supported behaviour stays available until its replacement qualifies. New unsupported variants are identified in the support matrix rather than silently coerced into a different transaction.
9. Closing value changes are visible in the ordinary stock ledger and reconcile to exact GL effects, including zero-on-hand and return cases. The N5 before/after values and C01–C10 cases pass. A report before the adjustment's effective date retains its earlier value; recorded-time/report-version evidence preserves an earlier issued report when later backdating is permitted.

Retain the company-wide Team posting lock until measurements and concurrency proofs justify a narrower design. Do not make lock redesign a prerequisite for the first correct flow.

### 6.1 Return and mixed-order acceptance cases

These are shared product scenarios, using synthetic or authorised anonymised data. P2.5 supplies identities; P3.5/P3.6 supply posting and costing; P4.6/P4.7 supply presentation and reconciliation. Run the relevant cases on each host/edition being enabled. Preserve existing functionality through compatibility routing where a replacement is not ready. Record the declared policy and independently expected quantity, value, GL, party/tax and settlement outcomes for each case.

| ID | Scenario | Required outcome |
| --- | --- | --- |
| R01 | Full and successive partial sales/purchase returns after invoicing | Source movement and invoice links remain distinct; each quantity and credit posts once; the remaining returnable/creditable balances stay correct |
| R02 | Customer or supplier return before invoicing | Reverse the relevant goods/cost/accrual effects and adjust the quantity still to invoice; no credit against a nonexistent invoice; test net billing and supported gross-bill-plus-credit treatment |
| R03 | An invoice is credited before any corresponding goods have moved | Credit changes the applicable party/tax/value entries without inventing a stock return; outstanding delivery/receipt commitments are explicitly corrected |
| R04 | Goods first/credit later, credit first/goods later, and combined posting | All permitted sequences reconcile to the same economic result when inputs/dates/policies match; interim pending work is visible and later steps reuse prior effects |
| R05 | Sales and purchase price-only credits, including one followed by a goods return | No quantity or physical-return allowance is consumed by the price credit; later credit limits account for the previous value allowance; required value-only cost effects are explicit |
| R06 | Unpaid, partially paid and fully paid originals; retain/apply/refund credit | Outstanding balances and allocation history reconcile; refund is not automatic; provider failure/retry cannot refund twice or reverse a confirmed goods movement |
| R07 | Sales return before/after a later supplier cost adjustment | Apply fixture N1; preserve original issue/return lineage and the reporting cutoff, including multiple layers and a later replacement issue |
| R08 | Supplier credit differs from the carrying value of returned goods | Apply N3 and variations for freight, fees and supported currencies; explain the variance and clear matched return accounts without inventing stock value |
| R09 | Different return warehouse, quarantine/damage, serial/batch and fractional UOM | Actual identities and posted conversions determine quantities; inspection stock is unavailable for sale; write-down/disposal is explicit; already-issued goods are not assumed available for supplier return |
| R10 | Duplicate retry, simultaneous returns and simultaneous combined/separate credits | One effect per operation; different request keys still respect source quantity/value limits; rollback leaves no partial postings |
| R11 | Reverse a return after credit, refund, reissue or subsequent cost adjustment | Follow a tested dependency-aware reversal/compensation sequence; preserve money, quantity and audit history; no deletion or fictitious stock restoration |
| R12 | Different posting periods, historical tax/discounts, foreign currency and rounding | Use stored source facts and the declared correction policy; explain exchange/rounding differences; closed reports remain reproducible and multiple partial credits reconcile |
| R13 | Return against imported/pre-upgrade origins and migrate an unfinished return | Retain source references, return/credit allowances, cost lineage and pending refunds without reposting the original transaction or inventing missing allocations |
| R14 | Existing supported return with unavailable original source | Apply a declared valuation/tax basis, permissions and visible provenance; no fabricated original invoice; unsupported cases remain explicit |
| R15 | Return before invoicing when an advance/deposit already exists | Under the supported advance/deposit policy, refund or reallocate only the remaining recorded balance with its applicable tax treatment; do not invent an invoice, lose the advance or refund twice |
| M01 | One sales order: sell 5 and return 2 of the same item | Preserve positive/negative lines, both gross tasks and original return source; net 3 is only a summary, not the stock/posting instruction |
| M02 | Same-item order nets to zero quantity and/or value | Apply N4; do not discard it, mark it complete automatically or omit stock/cost/tax effects; show both directions and their completion |
| M03 | Partial new delivery and partial return occur on different dates | Independent line progress and pending invoices/credits; negative ordered quantity does not create availability; test separate and combined confirmed exchanges, including quarantine |
| M04 | Mixed signed invoice versus linked invoice/credit documents | Under each advertised localisation/channel policy, post gross sale/return effects once; retain one party-entry owner and explicit allocation; test positive, zero and negative net amounts and an unpaid original invoice |
| M05 | Repeated item lines with different prices, source invoices, UOMs, batches or tax | Preserve each line's allocations and calculate charges/taxes/rounding per applicable line policy before totals; item-level netting cannot hide a mismatch or exceed a return limit |
| M06 | Upgrade/import, Solo offline use and Team concurrent posting of a mixed order | Preserve signs, source identities and partial progress; enforce authority and concurrency; no new offline refund privilege and no forced split into separate orders |

### 6.2 Independently calculated return fixtures

The following expectations use EUR, open periods, owned stock and no tax, exchange differences or extra charges unless stated. They describe the selected source-linked actual-cost flow; add independent expectations for other supported costing methods. Check every intermediate date and the posted vouchers as well as final totals. These examples do not authorise recalculating imported history.

**N1 — customer return and a later purchase-cost increase.** Receive 100 at provisional €10, deliver/sell 60 at €20, and receive a customer return of 10 before the supplier invoice. After the return, on hand is 50 worth €500 and cumulative net COGS is €500. The customer credit is €200, distinct from the €100 stock cost restored at that point. A supplier invoice establishing €12 for all 100 then leaves inventory at €600 and net COGS at €600: the €200 increase is €100 to held stock and €100 to net issued stock. Original issue cost becomes €720 and the attributed return cost €120; do not add the return's €20 adjustment twice. Repeat with the supplier invoice posted before the return: the final totals agree, while intermediate dated reports correctly differ. A subsequent replacement sale consumes stock under its own issue allocation.

**N2 — purchase return before the bill.** Receive 10 at €10, return 2 to the supplier before billing, then record a bill for the remaining 8 at €10. Final on hand and stock value are 8 and €80, the supplier payable is €80 and the matched goods-received-not-invoiced balance is zero. No separate supplier credit or second stock issue is created. Also test a supplier bill for all 10 followed by a €20 credit: preserve both commercial documents, link the already-posted return and reach the same final balances without moving the goods again.

**N3 — supplier credit differs from returned stock cost.** Receive and bill 10 at €10, leaving the €100 invoice unpaid. Return 2 with attributable carrying value €20; the supplier grants only €18 credit because of an agreed €2 charge. Final stock is 8 worth €80 and the supplier balance is €82. Under this fixture's chosen policy, the €2 nonrecoverable return charge is posted separately to its expense/variance account and the matched return clearing balance is zero. It must not be hidden by reducing stock by €18, duplicating the return or leaving an unexplained clearing difference.

**N4 — zero-net mixed sales order with different costs.** Begin with 3 units on hand worth €36 (€12 each). An earlier, fully paid sale delivered another 3 at selling price €20 and attributable cost €8 each. On one new order, enter +3 at €20 for the new sale and -3 at €20 linked to that earlier sale. First deliver the available 3 at their €12 cost, then receive the 3 returned units at their €8 source cost. Commercial net quantity and value are zero, but on hand ends at 3 worth €24 and current-period net COGS is €12 (€36 issue less €24 return). Preserve both movement/price components. Any invoice/credit netting is recorded once under the supported document policy, and the earlier paid invoice is not settled or refunded again. Test partial execution and the zero-net header before both movements are complete.

**N5 — visible closing adjustments after a mixed sale/return order.** Begin with the existing receipt SL-001 of 20 at €10, worth €200. One order has a +10 sale at €20 and a -2 return at €20 linked to an earlier paid sale whose attributable cost is €8. Delivery SL-002 posts -10 and -€100; return receipt SL-003 posts +2 and +€16. Before closing, the stock ledger therefore shows 12 units worth €116, net COGS €84 and net sales €160. The €160 customer payment is matched, leaving no customer balance; invoice/payment events do not move stock again.

A €40 freight bill applies exclusively to SL-001's 20-unit receipt and is already posted Dr Freight costs awaiting allocation €40 / Cr Supplier payable €40. Under this fixture's explicit pending-allocation policy, closing adds SL-004, quantity 0/value +€40 linked to SL-001, and SL-005, quantity 0/value -€20 linked to SL-002. The two are one atomic posting batch. Their GL is Dr Inventory €40 / Cr Freight costs awaiting allocation €40, then Dr COGS €20 / Cr Inventory €20. Exact GL-entry links must identify both legs of each adjustment, including when they share one voucher. Do not book the freight payable again.

| Measure | Before closing | Closing delta | After closing |
| --- | ---: | ---: | ---: |
| Stock quantity | 12 | 0 | 12 |
| Inventory value | €116 | +€20 | €136 |
| Net COGS for these movements | €84 | +€20 | €104 |
| Net sales | €160 | €0 | €160 |
| Gross profit for these movements | €76 | -€20 | €56 |
| Freight costs awaiting allocation | €40 debit | €40 credit | €0 |
| Customer outstanding | €0 | €0 | €0 |

The original posted movement values remain +€200/-€100/+€16. The attributed values after closing are +€240/-€120/+€16; their sum is €136. The remaining stock is 10 × €12 + 2 × €8. The older returned units receive none of this receipt's freight. The ledger displays both new zero-quantity rows; the before/after summary does not add a third posting. Any €156 running subtotal between SL-004 and SL-005 is within-batch arithmetic, not a separately committed balance. Repeat with cost allocation already completed by the freight/landed-cost operation: the closing run creates no duplicate adjustments.

### 6.3 Stock closing acceptance cases

P2.6 owns the lineage/storage contract, P3.7 owns posting and costing, P4.8 owns the inquiry and P6.6 owns preservation/recovery. Use independent expected results and the same scope/cutoff for ledger, GL and before/after comparisons. These are required future checks, not claims that tests have run.

| ID | Scenario | Required outcome |
| --- | --- | --- |
| C01 | N5 before and after the close | Three original stock rows remain unchanged; two zero-quantity rows appear by default; quantity stays 12 and value changes €116 → €136; COGS €84 → €104 and gross profit €76 → €56 |
| C02 | Drill from run/value entry/original transaction to GL and back | Original order line, receipt/issue/return, cost-source document and exact GL entries resolve within the company; amount allocations reconcile even when GL lines are consolidated |
| C03 | Report cutoff, same-date before/after and later permitted backdating | Earlier effective cutoff retains €116; selected-run checkpoint isolates its €20 delta; recorded-time/report-version evidence reproduces the earlier issued result; closed-period policy is enforced |
| C04 | Retry, restart and a fresh run over already allocated costs | No duplicate value/GL entries or freight payable, even with a new run ID; already allocated immediate-cost paths produce a no-adjustment close |
| C05 | A second close with a new €20 charge on the same 20-unit receipt | Before is €136, not €116; the new stock delta is €10 and COGS delta €10, producing €146 stock value and €114 net COGS; older returned units remain €16 |
| C06 | Reverse/correct a close, including later dependent issues/returns | Preserve original rows; add dated linked reversals/corrections and GL counterparts under the declared dependency policy; reports include effective reversal events rather than hiding original rows by current status |
| C07 | Fully consumed receipt, zero-on-hand item, return and zero-net mixed order | Value entries stay visible even when quantity or net inventory adjustment is zero; costs follow the correct origin/method/dimensions; unrelated return layers are unaffected |
| C08 | Failure inside a batch and partial progress of a larger run | No committed +€40 without its required -€20 counterpart in N5; each batch is atomic; restart preserves links and comparison basis; incomplete runs do not claim final completion |
| C09 | Solo offline, Team authority, upgrade/import and restore | The supported host preserves adjustment identities, GL links, cutoffs, comparisons and reversal history; no network dependency for supported Solo inquiries/closing and no second posting authority |
| C10 | Ledger filters, exports and accountant walkthrough | Default view/export includes value-only rows and run/original/GL links; movement-only filters are explicit; projections are not added as extra postings; posted unit cost remains original and zero-quantity unit cost is not fabricated |

## 7. P4 — metadata authority and simple workflows

**Work packages**

- **P4.1 Metadata contract:** version base entities, extensions, field types, links, validation, actions, permissions and workflow definitions. Preserve existing custom fields/property overrides. Team validates official commands against authoritative definitions; Solo installs the equivalent definitions locally.
- **P4.2 Profiles:** implement default simple workspaces and optional operational capabilities. Direct sales, payments and purchases remain short journeys. Advanced order approval, picking, dispatch and invoicing steps are configurable and are not compulsory for either edition. Preserve access to existing specialised tools.
- **P4.3 Routing:** route existing functional flows through the correct authority without changing their business result. Maintain a separate gap list for presently unrouted Team automation, manufacturing completion, session close and other unverified features; implement them as explicit work packages only when included in the release scope.
- **P4.4 Imported-book presentation:** expose source references and migration provenance in ordinary document/transaction inquiries. Opening entries must be included in balances and excluded from period turnover/expense. Reporting must distinguish as-of posted costs from latest attributed costs. Block generic editing or fresh submission of already-posted imported facts; route supported corrections and follow-on operations through the appropriate commands.
- **P4.5 Customer-profile portability:** run the same product build with independent profiles using different identities, account/dimension mappings, dates and enabled workflows, plus a fresh book without a source adapter. Verify isolation of configuration and data, upgrade/export continuity, and no customer-specific branches in core commands. Synthetic profiles are acceptable for this engineering gate.
- **P4.6 Business language and guided returns:** apply architecture section 2.1 to labels, previews, help, statuses and messages. Keep direct sales/purchases short. Present linked goods-return, credit and refund choices using business terms, with “Goods already returned” and “No goods returned” where applicable. Keep positive/negative lines in the standard sales-order grid and show delivery/return progress separately. Support mixed-order document generation without forcing separate orders. Source defaults and system-derived direction must prevent duplicate movement without making users manage internal flags. Use locality-appropriate customer/supplier credit terminology while retaining compatible underlying identifiers.
- **P4.7 Finance inquiries:** implement architecture section 7.1 with date/basis selection, stock-to-ledger reconciliation, receipt/invoice mismatches, returns awaiting credit, credits awaiting goods and cost adjustment explanations. Preserve gross sales/returns and purchases/returns alongside net totals, including zero-net mixed orders. Drill from the original line through stock/value, credit, tax and refund/allocation. Separate as-of posted results from latest-attributed contribution values.
- **P4.8 Stock ledger and closing comparison:** implement architecture section 7.2. Include posted movements and zero-quantity value adjustments by default, with posting/recorded dates, original movement/document line, closing run/batch, cost source and GL-entry links. Add a consistent run-scoped Original / Previous adjustments / Before / This closing / After view, with quantity, stock value and applicable COGS/margin scope. Preserve the original unit cost and label adjusted-cost projections separately. Support historical effective-date and recorded/report-version bases, clear filter labels and equivalent export detail. Keep previews distinct from posted rows and arithmetic within-batch subtotals distinct from committed balances.

- **P4.9 Solo owner experience:** implement architecture section 2.3 with dedicated simple navigation and guided setup, daily work and correction flows. Ask for business facts and derive accounting effects internally. No chart-of-accounts creation, debit/credit selection, posting-profile setup or finance training may be prerequisites for ordinary supported work. Keep advanced tools available outside mandatory owner journeys. Distinguish sales, receipts, profit and cash correctly; explain necessary terms and errors in context. Team's accountant/CFO workspaces retain appropriate financial detail and terminology.
- **P4.10 Accountant handover:** implement “Prepare reports for my accountant” with a date range, understandable completeness/status information, human-readable reports and structured exports. Include the relevant sales, credits, purchases/expenses, receipts/payments, outstanding balances, tax summaries and supporting-document references. Reconcile package totals and document identities against the selected book and period. Generate and save the package offline; track optional electronic delivery separately. No account-mapping or journal knowledge is required of the owner to prepare it.

**Outputs:** metadata migration, server validation, local metadata bundle, capability/profile definitions, a complete command-routing matrix, Solo owner journeys and accountant-report packages.

**Exit:** a custom field survives installation, upgrade and export; UI and API agree on permissions and required data; a workflow cannot mark a document posted without invoking its posting command. Profiles do not disable existing data or silently move Solo features into Team. Compare ordinary journeys against P0: no additional mandatory fields, ERP configuration or steps without a documented business need. A small multi-user Team company can select the same simple workflow as Solo.

Observe an operator and an accountant completing direct receipt/invoice, separate receipt/bill, partial customer/supplier return, price-only credit, paid-invoice credit/refund and mixed sale/return journeys for the declared scope. They must be able to identify what moved, what was credited, what remains payable/refundable and why cost changed using the displayed business terms, without choosing “physical” or “financial” flags. Check that entering a negative sales-order quantity preserves the user's intended return and does not immediately increase stock. Record confusing labels, unnecessary steps and unresolved reconciliation as acceptance findings; mockups alone do not satisfy posting correctness.

The accountant must also reproduce N5 before and after closing in the stock ledger, identify both adjustment rows, trace them to their original movements and GL entries, and explain €116 → €136 without a quantity change. Verify the run comparison, historical basis and export rather than relying only on a final balance or screenshot.

Evaluate Solo owner usability independently from these accountant checks. Observe non-finance users completing P4.9/P4.10 tasks with in-app guidance and no expert coaching; record completion, errors and assistance requests. Needing a finance person for a mandatory ordinary step fails this gate. The accountant then checks the resulting documents, balances and report package independently. A correct ledger does not by itself establish an understandable owner experience.

## 8. P5 — shared Rust adoption in Solo

**Work packages**

- **P5.1 Local host:** integrate proven components through the embedded bridge. The local host supplies state, clocks, identity and metadata, executes version checks and commits document, ledger, numbering, audit and required outbox effects in one SQLite transaction.
- **P5.2 Component cutovers:** move a bounded domain at a time: exact values/calculations, settlements, then supported posting and costing paths. A command has one selected implementation. Preserve untouched domains on the old engine until their dependencies and parity cases pass.
- **P5.3 Offline independence:** bundle required definitions/templates/assets and remove accidental network dependencies from first launch, book creation, normal posting and local reporting/recovery. Failures of optional external services are handled separately.

**Outputs:** an installable Solo build, versioned engine selection per book/component, offline acceptance evidence and updated local backup compatibility.

**Exit:** run a disconnected first-use and established-book journey: create or restore a book, invoice, receive/pay, return, adjust stock, reconcile, print/export, back up, close/restart and restore. Exercise existing supported specialised flows from P0. Advance the test clock through a prolonged disconnected period and verify that no elapsed-offline or online-entitlement lockout appears. Local printer/file access is tested through supported OS facilities.

Kill the process at transaction boundaries and restart: either the old state or the complete new posting exists, with numbering and retry safety intact. Compare Solo and Team results for equivalent agreed rules while retaining their different authority/numbering policies. If a target's embedded bridge is not ready, keep its existing supported implementation until compatible; do not replace offline work with a server dependency.

Add mixed-history acceptance cases: pay and settle an invoice posted before cutover, reverse a legacy posting, return goods issued by the previous costing engine and apply a new supplier-cost adjustment to a preserved legacy receipt. Use stored original facts and explicit compatibility adapters. Check balances, source links, dates, tax and cost attribution after each operation; matching migration-day totals is insufficient.

Include supplier returns, price-only credits, unfinished return/credit/refund stages and mixed positive/negative sales orders. Repeat the relevant R/M cases locally while disconnected, including restart after a combined operation and subsequent continuation on another date. Offline capability does not mean an external bank refund has completed.

For closing capabilities included in the Solo release, also exercise C01–C10 as applicable locally, including offline ledger/drill-down, before/after reconstruction and restart at the cost/GL transaction boundary. An unfinished port retains the existing supported costing path; it does not substitute a mandatory server close.

## 9. P6 — upgrades, recovery and migration between editions

**Work packages**

- **P6.1 Rehearsals:** exercise upgrade of old Solo books, Team databases, customised installations and supported backup versions on clean copies. Use the full P0 feature matrix, including mixed client/server versions, interrupted upgrades and old offline clients reconnecting.
- **P6.2 Recovery:** verify pre-cutover restore and post-cutover forward recovery. Version checks prevent an older executable writing an incompatible schema. A restore after new transactions requires an explicit recovery/replay procedure; simply downgrading the binary is not a rollback strategy.
- **P6.3 Solo-to-Team:** transfer a complete book with original IDs/numbers, attachments, customisations, history and opening layers; reconcile before activation. Define the handover point, source-book identity, migration generation, crash-safe resumption and retained read-only controlled Solo copy. Team rejects stale-authority submissions. An older executable or restored backup that stays offline cannot be remotely revoked: any divergent local postings require explicit reconciliation before import and must not silently become shared official history. Ordinary Team disconnection must not convert the book into independently posting Solo mode.
- **P6.4 Source handover rehearsal:** provide and exercise the reusable handover procedure on a copy: capture updates/reversals/backdating through a final source checkpoint, reconcile open operations/control balances, switch one posting authority, then recover without losing native post-cutover work. Treat reversion before live Atlas writes and recovery after them as different procedures. The source remains live authority during rehearsal; customer dates and operational owners are specified in their own plans.
- **P6.5 Unfinished returns and mixed orders:** migrate and recover separate goods/credit/refund progress, signed source lines, cumulative allowances and cost lineage. Exercise a credit or refund arriving after handover for goods already returned, and a return arriving after a previously posted credit. Retried source events and resumed provider notifications cannot create duplicate postings or lose pending obligations. Reconcile gross movements and credits as well as net balances.
- **P6.6 Closing history and recovery:** preserve canonical adjustment rows, original movement/cost-source references, GL entry allocations, run/batch/checkpoint identity, posting/recorded dates and reversals through upgrade, historical import, restore and Solo-to-Team handover. Preserve source-posted adjustment results without rerunning a source close algorithm. Reconstruct the accepted before/after basis and resume interrupted batches without duplicate effects; do not silently invent unavailable historic run metadata or before-state snapshots.

**Outputs:** rehearsed migration runbooks, compatibility manifest, recovery procedures, reconciled reports and support diagnostics.

**Exit:** no unexplained before/after financial or quantity differences; interrupted transfer resumes once; old clients either interoperate within the supported contract or stop safely with a clear upgrade message. After a restore, Team devices reconcile against the recovered server using the established recovery protocol. Solo restores work with local files and required locally held recovery material while offline.

Restore a pre-migration Solo backup after the book has moved to Team, create a local transaction, then attempt reconnection/import. Verify that stale lineage is detected, no duplicate or unauthorised official posting is accepted, and the local transaction remains available for explicit reconciliation. Repeat the P5 mixed-history lifecycle cases on upgraded books and through the Solo-to-Team handover.

## 10. P7 — device, pilot and release

**Work packages**

- **P7.1 Devices:** run installation, upgrade, performance, accessibility, printing and recovery on the declared platform/device matrix. A container build is not device acceptance.
- **P7.2 Pilots:** observe an owner-managed Solo business completing its normal work offline and a Team business using concurrent shared posting. Include a simple Team profile. Run month-end/report reconciliation and the late-cost example where relevant to the pilot. Include accountant/operator understanding of receipt, invoice, credit and payment terms; exercise applicable sales/purchase returns and a mixed positive/negative sales order, including pending stages and gross-to-net report reconciliation.
- **P7.3 Rollout:** release to a controlled cohort, monitor agreed operational measures, review evidence and expand. Keep package versions and recovery instructions attached to each release. Retire legacy code only after all mapped functionality and supported upgrade paths have a verified replacement.
- **P7.4 Repeatable commercial delivery:** verify clean installation, guided setup, supported configuration/extensions, upgrades, backup/restore, documentation and support diagnostics across the P4.5 profiles. Publish the release's capability/edition/adapter support matrix and known limitations. Preserve Solo's offline guarantees in licensing/distribution choices; customer extensions must have version compatibility and upgrade evidence.

- **P7.5 Unaided Solo acceptance:** on the release candidate, observe representative business-minded owners without finance training independently setting up a fresh book, creating an invoice, recording a receipt, entering/paying an expense or bill, checking outstanding amounts, correcting a mistake and preparing the accountant package for a chosen period. Include stock tasks only for the selected business profile. Use in-app guidance, without developer/accountant coaching, and exercise the offline contract. Record observations and unresolved comprehension failures. An accountant separately reconciles the exported records and summaries; professional review cannot substitute for owner usability. These are required release results, not claims that testing has already passed.

A customer deployment that uses historical migration additionally needs its own accepted pilot, later-period reconciliations, required workflow checks and handover evidence. Those customer results do not replace product device, operational or release acceptance. A product release is assessed against its declared scope and is not automatically conditional on one customer's migration schedule.

**Exit:** Kevin records business acceptance against the preservation matrix; unresolved defects are explicitly assessed against the release's scope. Existing commercialisation requirements remain linked and must have evidence. The architecture project does not declare signing, fiscal approval, provider integration, production recovery or customer acceptance complete merely because development tests pass.

## 11. Reusable migration capability and adapter qualification

### 11.1 Product deliverables and customer plans

The product supports a configurable opening plus preserved transaction-level history and native continuation. Architecture section 10 defines the shared contract. A customer plan supplies its legal entities, source snapshot, opening date, pilot window, mappings, expected reports, custom workflow decisions and actual handover. Those values must not be built into the kernel or standard product defaults.

| Reusable deliverable | Product package | Required evidence |
| --- | --- | --- |
| Migration/profile contract | P0.4/P0.5 | Versioned profile fields, source support matrix, dependency rules and neutral fixtures |
| Canonical importer | P1/P2.4 | Exact amounts/IDs, atomic bounded batches, one posting owner, provenance, restart and conflict handling |
| Opening and continuity | P2/P3.4 | Usable cost layers, AR/AP, unfinished operations and tested follow-on actions |
| Standard reporting/configuration | P4.4/P4.5 | Source-linked documents, correct as-of reports, independent profiles and no data/configuration leakage |
| Handover/recovery tools | P6.4 | Final checkpoint/change capture, one authority and recovery preserving new target work |
| Supported commercial adoption | P7 | Edition/host/adapter qualification, documented limitations and repeatable deployment/support |

The AX adapter is an initial planned source implementation. Its table/status interpretation stays outside the kernel; client-specific mappings remain profiles/extensions. Qualifying AX does not automatically qualify other ERP sources. Further adapters are prioritised, implemented and tested against the same contract. Publishing a support claim requires evidence on the stated source version and target host/edition.

### 11.2 Reusable proof scenarios

| Capability | Required proof |
| --- | --- |
| Opening | Closing/brought-forward GL, physical stock, usable cost layers, AR/AP and unfinished operations reconcile; opening does not create period turnover/expense |
| Cross-boundary recognition | Earlier receipts invoiced after opening, including partial recognition, keep quantity unchanged and replace only the recognised provisional value |
| Later costs | Adjustments reach remaining stock and already-issued quantities with correct dates, vouchers and attribution; summary fields do not duplicate detailed adjustments |
| Earlier dependencies | Returns/settlements/costs against pre-opening records resolve without reposting old movements or revenue |
| Returns and signed orders | Goods/credit/refund progress, positive/negative line identities, independent return limits and cost lineage survive; zero-net headers do not hide missing events |
| Operations and units | Transfers/transit/WIP, repeated items, dimensions, original UOM conversions and commitments preserve distinct meanings |
| As-of reporting | Effective and recorded dates, adjustments and reversals reproduce the declared reporting basis; future events do not leak into earlier cutoffs |
| Retry/recovery | Repeat packages/events, interrupt either side of commit, resume and detect changed payloads under the same identity without duplicate effects |
| Native continuation | Subsequent Atlas actions against imported origins work on a separate restored copy, preserving the source-derived book for further imports |
| Portability | The same build works with independent identities/mappings/dates and a fresh book without legacy configuration; customer data/configuration remain scoped |

Use independently calculated fixtures, including the numeric P3 examples. A customer's full-company reconciliation requires its complete declared opening/event set; a selected-item sample cannot establish the trial balance. Genuinely absent real-data scenarios are covered synthetically in isolated fixtures. Do not fabricate them inside source-derived books or hide difficult records by silently excluding them.

### 11.3 Throughput, reconciliation and source completeness

Stage once; validate identities, company scope, references and balanced vouchers in sets; commit bounded dependency-complete batches with durable checkpoints. Rebuild projections at defined stages or affected scopes, reconcile in bulk and investigate exceptions. Avoid per-row history replay, repeated global scans and rerunning unchanged packages. Measure extraction, transformation, load, rebuild and reconciliation separately.

At opening and reporting cutoffs compare quantities by physical dimensions, valuation by cost scope, inventory/interim/WIP accounts, period COGS, full trial balance, dated party residuals, tax where supported and cost attribution. Use stored amount/quantity precision, classify representation/rounding differences and resolve unexplained residuals without convenience balancing journals.

Each adapter must capture changed, cancelled, reversed, deleted where applicable and backdated source events, including old records updated after opening. A changed accepted payload triggers versioned rebuild or supported audited correction, not a duplicate posting or silent overwrite. Before-opening corrections can require a revised baseline and affected-period reconciliation. Do not assume insert-only extraction or a business-date watermark establishes completeness.

### 11.4 Delivery ownership and next implementation step

Keep the product capability backlog separate from customer migration delivery. Product P0 establishes preservation, adoption contracts and the capability/extension map; P1/P2 then prove the exact domain and canonical import boundary in a bounded slice. Each customer project can profile its authorised source and prepare expected results in parallel. Product releases remain governed by their declared support scope, and customer deployment gates use their own evidence.

Customer-specific delivery workstreams, selected openings/pilots and acceptance criteria are maintained in separately controlled customer deployment plans. Those plans reference these product work packages instead of duplicating a separate product roadmap. Customer datasets and operational plans are not part of this shared product repository.

## 12. Evidence, CI and implementation control

Each work package records:

| Evidence field | Required content |
| --- | --- |
| Identity | Phase/work-package ID, owner, date, exact Core/Hub/backend/kernel revisions |
| Scope | Features/editions affected, supported prior versions and relevant known limitations |
| Data and expectations | Fixture/book version, independent expected results, report cutoffs and policy version |
| Source migration, when applicable | Source instance/company/partition, snapshot/checkpoint, opening-basis version, package/event counts, original IDs, adapter/profile/mapping/import versions and per-period reconciliation |
| Execution | Commands/scenarios, environment/device, results and failure artefacts |
| Reconciliation | Before/after totals, source-line checks, metadata/numbering continuity and explained differences |
| Return and workflow evidence, when affected | R/M/N case IDs, policy/document mode, original movement/invoice references, gross signed quantities, cost versus credit, tax/party/clearing totals, refund/allocation state and observed user understanding |
| Closing evidence, when affected | C01–C10/N5 results, run/batch/checkpoint and policy, original/cost-source/value/GL IDs with allocated amounts, posting and recorded cutoffs, before/delta/after figures, export/filter behaviour, retry and reversal evidence |
| Recovery | Interruption points exercised and permitted recovery route |
| Acceptance | Reviewer, product decision where needed, remaining work and release eligibility |

Reuse shared accounting fixtures and add cases where changed semantics require them. Keep independent calculations for new rules; parity with two implementations of the same mistake is insufficient. Maintain exact cross-repository pins and versioned wire/metadata contracts.

Use targeted CI for affected components and cache dependencies. Documentation-only changes need document/link checks. Changes touching amounts, costing, posting, persistence, migrations, permissions or sync require the applicable invariant and PostgreSQL/SQLite integration suites. Run the full cross-repository suite for release candidates and materially shared-contract changes. Native targets need build coverage when shared bridge/packaging changes; release acceptance needs actual devices. Avoid duplicate expensive suites on unchanged commits without a reason.

Implement one bounded work package at a time. Its completion report states the behaviour changed, preserved features, exact evidence, remaining limitations and next eligible package. Do not add a new module, general plugin runtime or new frontend merely to progress this plan.

No calendar duration or completion percentage is asserted. After P0/P1, estimate product packages from measured implementation effort and available staffing. Estimate each customer migration separately from its source profiling and bounded pilot results. Keep design, automated evidence, device evidence, product release acceptance, customer data acceptance and customer operational handover as separate status fields.

## Source baseline

- Architecture revision 0.6, especially sections 1.1, 2.1–2.2, 6.1–6.3, 7.1–7.2 and 10.1–10.6, governs product boundaries, business terminology, returns/mixed orders, visible closing adjustments, reporting and historical import.
- Customer source evidence, dates and delivery workstreams remain in the separately controlled deployment plans described in section 11.4.
- User clarification: Atlas is a commercial product for multiple customers, with customer migrations documented separately.
- User clarification on 31 December 2026: retain the internal stock model, use familiar accounting terms and simple workflows, handle sales/purchase returns carefully, and allow negative return lines alongside positive sale lines on a normal sales order. External workflow references are recorded in the architecture; these work packages specify Atlas requirements, not completed implementation or identical behaviour in another ERP.
- Further user requirement on 31 December 2026: show stock closing adjustments in the stock ledger with before-and-after values and links to original transactions and GL entries. N5 and the closing cases turn the agreed worked example into implementation and acceptance requirements.

- [Core architecture](https://github.com/KevinBusuttil/mercantis.core.flutter/blob/2ab94efb9e78b3e66b7229c002b30e70761f1bc4/ARCHITECTURE.md)
- [Backend posting implementation](https://github.com/KevinBusuttil/neuradix-atlas-team-backend/blob/9778d33a0e4414bb389f26af1bfb027fb1b8f9dd/src/posting/engine.rs)
- [Posting schema](https://github.com/KevinBusuttil/neuradix-atlas-team-backend/blob/9778d33a0e4414bb389f26af1bfb027fb1b8f9dd/migrations/0002_postings.sql)
- [Fulfilment conversion](https://github.com/KevinBusuttil/mercantis.hub.flutter/blob/08a7b91108c3273cc142dd31c5944a9ed177ef5a/lib/modules/selling/hub_document_conversion.dart)
- [Team posting authority](https://github.com/KevinBusuttil/mercantis.hub.flutter/blob/08a7b91108c3273cc142dd31c5944a9ed177ef5a/docs/team/TEAM_POSTING_AUTHORITY.md)
- [Team scope and pilot](https://github.com/KevinBusuttil/mercantis.hub.flutter/blob/08a7b91108c3273cc142dd31c5944a9ed177ef5a/docs/team/TEAM_1_0_SCOPE_AND_PILOT.md)
- [Commercialisation status](https://github.com/KevinBusuttil/mercantis.hub.flutter/blob/08a7b91108c3273cc142dd31c5944a9ed177ef5a/docs/release/COMMERCIALISATION_STATUS.md)

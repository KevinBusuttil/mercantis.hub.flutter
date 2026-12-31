# Neuradix Atlas — phased evolution plan

31 December 2026 · Plan revision 1.2 · Status: planned, not implemented

Companion to **BTL_Rust_ERP_Architecture_v0_1.md**, internal architecture revision 0.4. The filename of the architecture is retained for continuity. This plan evolves the existing Core, Hub and Team backend; it does not start a separate ERP or replace Flutter.

Revision 1.2 adds mandatory internal physical/financial cost and adjustment history, with optional UI detail, to the accounting work packages established in revision 1.1. Phase 0 remains baseline work; new storage, posting, costing and UI behaviour is implemented only in later phases.

## 1. Outcome and product guarantees

Deliver a stronger Rust business core and AX-inspired transaction relationships while preserving Atlas's existing functionality and data. Solo remains a simple, standalone application for a person managing a small business. Team adds shared working and central posting authority; it can retain the same simple workflow.

These requirements apply to every phase:

- **Solo works without a backend, container, cloud account, online subscription check, online licence validation or recurring connection.** After installing the application, users can create a book and perform supported local work while disconnected. Installed metadata, business rules and print assets are local.
- **Offline work includes existing supported sales, purchases, payments, stock, accounting, reporting, printing through an available local/OS print route, file import/export and local backup/restore.** Online email delivery, payment providers, commerce feeds or remote AI may require a connection, but their unavailability cannot block local bookkeeping. Preserve existing local processing alternatives.
- **Keep existing Solo capabilities in Solo.** Simpler defaults may hide optional tools from everyday navigation, but users retain access to their installed features and customisations. Joining Team does not require adopting advanced ERP processes.
- **Preserve Team's authority model.** Drafts may be local; official shared postings require the server, with the existing specifically defined offline POS confirmation exception. Ordinary invoices must not accidentally acquire offline posting authority.
- **Preserve existing supported costing methods, currencies, units and workflows.** The EUR/FIFO example below is a proof case, not a reduction of moving-average or supported foreign-currency functionality.
- **Do not silently rederive posted history.** Existing balances, original document numbers, custom fields and historical reporting bases survive an upgrade. Known defects are documented separately and corrected explicitly, not concealed by a migration.
- **Give accounting changes distinct meanings.** Physical movement, financial invoicing and later cost settlement are separate facts. Stock Count, Cost Adjustment, Stock Write-down, Period-end Review and Opening Stock / Migration have distinct accounting purposes. Preserve simple entry, useful defaults and local execution; do not make manual AX-style closing or separate approval roles compulsory for ordinary Solo work.

Preservation means retaining verified functionality and documenting pre-existing limitations. A screen or planned feature is not automatically a working capability. Currently unrouted Team automation and other recorded gaps stay visible until implemented and tested; this plan must not claim them complete.

## 2. Baseline, ownership and sequencing

The source review used Core `2ab94ef`, Hub `08a7b91` and Team backend `9778d33`, with current-main evidence from 5 November 2026. Reverify branch heads and the hub's pinned dependencies at P0. The review did not execute new tests or establish production readiness.

| Phase | Main outcome | Prerequisite | Likely implementation location |
| --- | --- | --- | --- |
| P0 | Preservation, accounting/stock cases and compatibility/performance baselines | None | All three repositories and release evidence |
| P1 | Typed decimal domain boundary and embedded Rust feasibility | P0 | Backend Rust library, Core bridge spike, shared fixtures |
| P2 | Stable transaction identities and versioned storage migration | P1 contracts | Core SQLite, backend PostgreSQL, Hub conversions |
| P3 | Inventory lifecycle, cost allocation and distinct reconciliation operations | P2 | Rust domain, storage adapters, Hub stock workflows/reports |
| P4 | Metadata authority and simple/advanced workflow profiles | P1 contracts; P2 for integrated persistence | Core metadata/UI, Hub, backend |
| P5 | Incremental Solo adoption of shared Rust components | P1/P2; each component's P3/P4 rules ready | Core local host and Hub |
| P6 | Historical import, upgrade, recovery and Solo-to-Team rehearsals | P3/P4/P5 for the release's declared scope | All repositories |
| P7 | Device, pilot and staged release acceptance | P6 | Release packages and operational evidence |

P4 schema/profile design can proceed alongside P2/P3. P5 can adopt a proven component before every advanced Team capability exists; its cutover gate is component-specific. Migration and recovery tests begin with P1/P2 and accumulate through P6. Existing support and commercial-pilot work need not wait for the full evolution programme.

Kevin owns product boundaries and costing-policy decisions. The implementing engineer owns code and migration evidence. An independent reviewer checks financial invariants and recovery; an operator/accountant validates the pilot's business results. Where one person performs several roles, record that fact and obtain a second review for financial cutovers.

## 3. P0 — preserve the working product

**Work packages**

- **P0.1 Inventory:** enumerate existing routes, commands, module registrations, reports, integrations, customisation tools and backup formats. Record Solo and Team separately, including optional and specialised modules. Use code and execution evidence, not the README alone.
- **P0.2 Reference books:** prepare synthetic books and reuse non-client fixtures covering each supported workflow. Capture documents, posted entries, open balances, stock layers/balances, tax totals, numbering state, attachments and metadata versions at fixed cutoffs.
- **P0.3 Compatibility:** record API, schema, shared-fixture and pinned-package versions. Map affected files and define how implementation will coexist with the current release. Link existing commercialisation gates instead of duplicating contradictory status lists.
- **P0.4 Accounting and migration baseline:** index ACC-01–ACC-09 below; record existing posting policies, interim accounts, physical/financial/settlement states, adjustment meanings and reporting bases. Capture reproducible current results and separate target expectations/gaps. Measure an existing supported import/bulk path on disposable synthetic data if available; otherwise document its absence and the later benchmark contract. Do not build an importer or change runtime behaviour in P0.

**Outputs:** a feature-preservation matrix, reference datasets, expected reports, current-version manifest and a short decision log. Each feature row has edition, entry point, current evidence, known limitation, owning component, replacement work package and acceptance case. Add `ACCOUNTING_AND_STOCK_BASELINE.md` and `PERFORMANCE_BASELINE.md` under Hub `docs/evolution/phase-0/`, with case IDs linked to inputs, raw results, independent expectations and execution evidence.

**Exit:** every discovered current feature is classified; representative supported flows run on the baseline; existing failures are distinguished from regressions. Record a Solo walkthrough's required setup, fields and actions so later work can demonstrate that normal operation has not become more complicated. No migration starts with unidentified posted-data formats.

### P0 accounting reference catalogue

Use synthetic books with invented business identifiers. Do not copy client ledgers, vouchers or the private migration conversation into the repositories. Monetary examples below are controlled fixtures, not a claim that source-company transactions were independently verified.

| Case | Required baseline and target contract | Later owner |
| --- | --- | --- |
| ACC-01 Direct and separated sale | Compare one-action sale with delivery then invoice on the same day. Capture quantity, interim/final vouchers, receivable, tax and cost. No duplicate stock issue. Preserve separate source events where they exist; journal-line count is not a correctness measure. | P1.4 / P3.4 |
| ACC-02 Partial and cross-period invoicing | Deliver before a period cutoff, invoice partly afterwards; include repeated items and allocations across multiple deliveries/receipts. Clear only original interim amounts for invoiced quantities, including final rounding residuals. Record permitted invoice-before-movement behaviour separately. | P2.1 / P3.4 |
| ACC-03 Late cost and return | Use the section 6 FIFO example: receive 100 at €10, issue 60, invoice at €12; then return goods with traceable original and adjusted cost. Specify moving-average expectations independently under the preserved policy. | P3.2–P3.3 |
| ACC-04 Physical count | 100 units at uniform €10, 98 counted: quantity -2, inventory -€20, shortages expense +€20. Include positive differences and a movement during counting; record cutoff/revalidation rules and valuation basis without replacing unaffected layers. | P3.5 |
| ACC-05 Cost change with no stock remaining | Invoice/charge arrives after the relevant goods have all been sold. Capture the policy's expense/settlement effects with zero physical movement; do not create stock merely to record the value correction. | P3.3 |
| ACC-06 Write-down and reversal | Retain quantity and underlying cost; distinguish write-down expense/allowance from purchase-cost correction. Derive reversal limits and later sale/disposal treatment without expensing the same loss twice. | P3.5 |
| ACC-07 Period review and GL bridge | Explain stock value movements and reconcile inventory, interim/clearing and allowance components to their GL accounts at a defined scope/cutoff. Show unresolved estimates, closed-period corrections and original/as-of/latest cost separately; no unexplained balancing plug. | P3.6 |
| ACC-08 Historical import and continuity | Define preservation of vouchers, dates, source IDs, original costs, close adjustments, settlements and remaining layers. Record existing import/retry behaviour where available and requirements for later payment, return, reversal and cost adjustment. Distinguish opening-only from full-history imports. | P2.4 / P6.4 |
| ACC-09 Cost history and optional detail | Capture physical cost, original financial cost and individual dated adjustments. Cover full/partial invoicing, sequential adjustments/reversal, zero versus absent cost, GL posting status, as-of versus latest views and unknown legacy history. Detail visibility must not change capture/calculations or offline operation. Use architecture section 6.2's €1,000 / €1,200 / €100 and partial €1,080 examples under their stated assumptions. | P1.4 / P2.2 / P3.2–P3.6 / P4.4 / P5.3 |

For every case, distinguish **observed baseline**, **independent expectation under the current policy**, and **new target requirement**. Execute supported cases using the current engine; unsupported target paths remain explicitly unimplemented with documented expectations. A missing future feature does not require implementing it to finish P0. Missing execution evidence for an existing representative supported flow remains an open P0 criterion. Static analysis, expected journals and real test results are different evidence types.

The performance baseline records workload shape, source revisions, hardware, dataset size, elapsed extraction/mapping/validation/write/reconciliation time, reconciled business documents/vouchers per hour, ledger rows and resource use where measurable. Reuse an existing safe path; do not benchmark production or infer throughput from an in-memory unit test. No numerical target or completion time is invented when a runnable import path is absent.

## 4. P1 — domain contracts, decimals and local feasibility

**Work packages**

- **P1.1 Typed boundary:** introduce explicit command types for one bounded flow, beginning with amounts and payment allocation. Separate parsing/validation, deterministic domain calculation and persistence. Define a posting plan with version preconditions; the host checks mutable state and commits it atomically. Retain the current public command shape through an adapter where practical.
- **P1.2 Numeric contract:** define money, price, quantity, percentage and exchange-rate types, scales, maximums, overflow behaviour and rounding points. Specify decimal strings or an equivalent lossless wire representation. PostgreSQL uses appropriate `NUMERIC` columns. SQLite uses an exact scaled-integer or canonical-text codec selected per field; no `REAL` coercion or floating-point SQL aggregation may reintroduce error. Exact calculations and report reductions use verified arithmetic.
- **P1.3 Embedded proof:** package a small Rust calculation component inside Flutter on the existing platform targets. Demonstrate local invocation, error handling, startup, process restart, binary packaging and offline execution. No sidecar server or network request is permitted. Select and pin the bridge only after this evidence.
- **P1.4 Accounting contracts:** specify physical movement, financial allocation and value-settlement events, posting-policy versions, partial interim clearing and correction links. Require physical cost, original financial cost and individual adjustment records for each applicable movement/allocated quantity, including exact amounts/currency, effective/recorded dates, policy and GL posting status. Define zero, absent/not-applicable and unknown legacy values distinctly; record which cost basis each adjustment affects. Define count observation/cutoff, cost-adjustment, write-down and period-review commands with distinct meanings. Specify normal direct-sale/count defaults without extra mandatory forms. Contract work does not select new production behaviour; preserve existing commands through adapters.

**Outputs:** domain and numeric specifications, a reusable Rust library with a bounded interface, compatibility fixtures and native-build evidence. Keep its packaging within the existing project structure unless a separate package repository is justified by dependency needs.

**Exit:** independent expected cases cover currency rounding, negative amounts, partial settlements, large values, UOM precision and invalid input. Old/new agreement is checked, but matching an old error is not acceptance. Baseline scenarios remain available through the existing engine while the new component is unselected.

**Float migration rule:** design a canonical conversion using stored source values, existing posted amounts and their documented rounding policy. Archive original values and report differences. A blanket SQL cast or fresh invoice recalculation is insufficient. Unexplained differences stop that book's migration and produce a reconcilable exception report.

## 5. P2 — transaction identity and storage evolution

**Work packages**

- **P2.1 Relationships:** add stable internal IDs for document lines and explicit order-to-fulfilment and fulfilment-to-invoice quantity allocations. Preserve business numbers separately. Support repeated items, partial quantities and several receipts/deliveries represented on one invoice. Replace item-total matching where it loses source-line identity.
- **P2.2 Hybrid schema:** retain flexible drafts, custom fields and posted document snapshots. Add relational economic facts and foreign keys, with company consistency. Reuse existing GL, party, tax and settlement structures where their meaning fits. Persist original physical/financial cost bases and linked adjustment/reversal records, with source and quantity allocations; any summary totals are derived/rebuildable rather than separately editable authorities. Define one authoritative owner for each fact and derive snapshots/projections within the same transaction.
- **P2.3 Migration:** implement staged, versioned schema/data conversion for PostgreSQL and SQLite. Use explicit legacy-ID maps, resumable checkpoints, preflight storage checks and a compatible backup. Preserve attachments, custom definitions, numbering/recovery state and report cutoffs.
- **P2.4 Historical mapping contract:** define constrained source packages, original voucher/line IDs, source snapshot/lineage, physical/financial dates, original costs and dated adjustments, settlement links and reconciled remaining layers. Define opening-only versus full-history modes, idempotency keys and exception handling. Map original stock counts separately from costing/close adjustments. Carry the available physical/financial cost bases and individual dated adjustments rather than only a current total. Missing evidence remains labelled legacy provenance; implement the import execution/rehearsal in P6.4 after the affected domain rules are ready.

**Outputs:** schema migrations, mapping specifications, migration preview/reconciliation and adapters for existing clients/reports.

**Exit:** reference books reconcile before/after by company, account, party, stock position and tax category. Repeated-item lines retain the correct price and source allocation. Interrupt conversion at defined checkpoints and resume without duplicated records. Unresolvable historical line links remain labelled legacy provenance; do not fabricate precision absent from source data.

**Cutover:** add and backfill first, reconcile, then switch the writer for the selected book/component. Shadow calculation is read-only. Do not have both engines post independently or allow both the JSON snapshot and typed record to be edited as authorities. Retain compatibility data until the documented retention and upgrade conditions are met.

## 6. P3 — inventory lifecycle, costing and reconciliation

**Work packages**

- **P3.1 Quantity model:** implement enabled physical dimensions and explicit reservations. Defaults preserve the simple existing item/warehouse workflow. Optional batch, serial, location and status controls appear only for workflows using them. Keep physical tracking separate from valuation scope.
- **P3.2 Valuation:** persist receipt layers, issue allocations and dated value-only adjustments. Retain both original physical and financial costs, with each adjustment's source, affected basis, dates and voucher/status. Derive current/as-of costs without double-counting historical physical values or adjustments absorbed at financial update. Preserve existing FIFO and moving-average behaviour under explicit policy versions. Retain source links for transfers, production consumption/output and returns where already supported. Define backdating, negative stock, partial invoicing and closed-period treatment before changing those behaviours.
- **P3.3 Financial linkage:** apply each policy's supplier price/charge differences to remaining inventory, issued quantities and applicable expense/variance accounts, with matching GL entries and source attribution. Cover zero-on-hand cases. Extend as-of stock/Contribution views to distinguish original posting cost, adjustments effective by a cutoff and latest attributed cost.
- **P3.4 Physical/financial posting:** implement typed receipt/delivery-to-invoice allocation, policy-based interim accounting, reversal of original interim amounts for invoiced quantities and explicit financial postings. Cover differing physical/financial costs, partials, rounding, returns and allowed event orderings. Never move stock twice. A direct sale remains one atomic action without mandatory order/dispatch documents. Financial invoicing and final cost settlement retain separate states.
- **P3.5 Stock controls:** implement distinct Stock Count, Cost Adjustment and Stock Write-down commands using existing capabilities where suitable. Count observations produce differences against a validated cutoff; preserve intervening movements and unaffected layers. Give gains a supported cost basis, classify losses by reason, retain underlying cost/allowance and constrain write-down reversals. Expose existing generic adjustments through compatible actions without deleting old records or functionality.
- **P3.6 Financial review:** implement the CFO stock roll-forward and component-to-GL reconciliation, including interim stock, transit and write-down allowances where applicable. Distinguish original physical cost from the outstanding provisional portion, original financial cost from its adjustments, and management estimates from GL-posted amounts. Explain original/as-of/latest cost and zero-on-hand expense adjustments. Expose source, reason, before/after quantity/value, dates, policy and debit/credit preview. Provide a controlled period-end review with visible estimates/exceptions, no automatic balancing plug and no silent change to closed history.

**Outputs:** inventory schema and services, versioned posting/costing policies, distinct stock-operation commands, reconciled reporting views and an explanation of each adjustment. Avoid imposing AX's periodic close merely to resemble its model; normal Solo work must remain available without a mandatory manual costing batch. Declare each policy, its incremental or periodic settlement needs, and how legacy layers are brought forward. Enabling new policy behaviour requires a verified conversion; it must not rewrite preserved history.

**Exit scenarios**

1. For the new FIFO path with complete receipt-to-issue attribution and COGS recognised on issue: receive 100 units at provisional €10, issue 60, then invoice the receipt at €12. Forty units remain worth €480; cumulative COGS is €720. The €80/€120 allocation and its vouchers are traceable. Assume an open period and no VAT/other charges for this isolated case.
2. Cover moving average, existing supported currencies/UOMs, multiple receipt layers, partial invoices, repeated SKU lines and returned quantities. Derive expectations under each method's preserved policy; do not require moving average to adopt the FIFO example's allocation automatically.
3. Post a late cost change affecting a closed period under the selected policy. Original reported history remains reproducible; an authorised reopening or later adjustment is explicit.
4. Concurrent sales/reservations cannot double-consume the same available quantity; rollback leaves no partial stock/accounting effect. Preserve the separately defined Team offline POS shortfall handling.
5. Ledger valuations reconcile to control accounts at agreed cutoffs. Measure representative busy-item history and document why the new approach meets the workload without unnecessary global replay.
6. ACC-01/02 prove no double movement, exact partial interim clearing and correct period-cutoff balances. Changing account defaults afterwards must not change the original vouchers or their traceable corrections.
7. ACC-04/06 prove separately explained count gains/losses and write-downs/reversals. The 100-to-98 count posts debit shortages €20 / credit inventory €20, with no change in cost of remaining units under the fixture assumptions. Concurrent or intervening movements cannot be lost.
8. ACC-05/07 prove a cost correction on fully sold goods, matched inventory/expense/control accounts, transparent allowances/estimates and reproducible closed-period reports. A report discrepancy is an exception, not permission to insert an unexplained journal.
9. ACC-09 preserves the €1,000 physical snapshot, €1,200 original financial cost and separate €100 adjustment, deriving €1,300 without double counting. Its partial variant derives €1,080 from 40 invoiced and 60 uninvoiced units. Receipt-only cutoffs exclude future financial costs; dated adjustments and their reversals reproduce later cutoffs. Zero cost is not treated as missing. Provisional adjustments absorbed into financial cost are not applied twice. Missing imported stages remain labelled legacy gaps.

Retain the company-wide Team posting lock until measurements and concurrency proofs justify a narrower design. Do not make lock redesign a prerequisite for the first correct flow.

## 7. P4 — metadata authority and simple workflows

**Work packages**

- **P4.1 Metadata contract:** version base entities, extensions, field types, links, validation, actions, permissions and workflow definitions. Preserve existing custom fields/property overrides. Team validates official commands against authoritative definitions; Solo installs the equivalent definitions locally.
- **P4.2 Profiles:** implement default simple workspaces and optional operational capabilities. Direct sales, payments and purchases remain short journeys. Advanced order approval, picking, dispatch and invoicing steps are configurable and are not compulsory for either edition. Preserve access to existing specialised tools.
- **P4.3 Routing:** route existing functional flows through the correct authority without changing their business result. Maintain a separate gap list for presently unrouted Team automation, manufacturing completion, session close and other unverified features; implement them as explicit work packages only when included in the release scope.
- **P4.4 Accounting presentation:** provide familiar Stock Count, Cost Adjustment, Stock Write-down and Period-end Review entry points, plus a separate opening/import path. Solo's default count journey is Count Stock → Review Difference → Post, with account defaults and a plain-language effect preview. Provide a normal current cost/value with a provisional indicator and an optional Cost history detail view using architecture section 6.3's labels. Hiding detail must not alter stored history, calculations, authorised API/export access or permissions. Approval roles are optional Team controls; no second user, extra mandatory forms, online cost service or manual close batch becomes necessary for ordinary Solo operation.

**Outputs:** metadata migration, server validation, local metadata bundle, capability/profile definitions and a complete command-routing matrix.

**Exit:** a custom field survives installation, upgrade and export; UI and API agree on permissions and required data; a workflow cannot mark a document posted without invoking its posting command. Profiles do not disable existing data or silently move Solo features into Team. Compare ordinary journeys against P0: no additional mandatory fields, ERP configuration or steps without a documented business need. A small multi-user Team company can select the same simple workflow as Solo.

## 8. P5 — shared Rust adoption in Solo

**Work packages**

- **P5.1 Local host:** integrate proven components through the embedded bridge. The local host supplies state, clocks, identity and metadata, executes version checks and commits document, ledger, numbering, audit and required outbox effects in one SQLite transaction.
- **P5.2 Component cutovers:** move a bounded domain at a time: exact values/calculations, settlements, then supported posting and costing paths. A command has one selected implementation. Preserve untouched domains on the old engine until their dependencies and parity cases pass.
- **P5.3 Offline independence:** bundle required definitions/templates/assets and remove accidental network dependencies from first launch, book creation, normal posting and local reporting/recovery. Failures of optional external services are handled separately.

**Outputs:** an installable Solo build, versioned engine selection per book/component, offline acceptance evidence and updated local backup compatibility.

**Exit:** run a disconnected first-use and established-book journey: create or restore a book, invoice, receive/pay, return, adjust stock, reconcile, print/export, back up, close/restart and restore. Exercise existing supported specialised flows from P0. For the selected new components, include count variance, cost adjustment, write-down and accountant's period review/reports entirely locally. Run ACC-09 with detail hidden and shown, then restart and restore a local backup: original cost bases, adjustment history and as-of results remain available without contacting a server. Advance the test clock through a prolonged disconnected period and verify that no elapsed-offline or online-entitlement lockout appears. Local printer/file access is tested through supported OS facilities.

Kill the process at transaction boundaries and restart: either the old state or the complete new posting exists, with numbering and retry safety intact. Compare Solo and Team results for equivalent agreed rules while retaining their different authority/numbering policies. If a target's embedded bridge is not ready, keep its existing supported implementation until compatible; do not replace offline work with a server dependency.

Add mixed-history acceptance cases: pay and settle an invoice posted before cutover, reverse a legacy posting, return goods issued by the previous costing engine and apply a new supplier-cost adjustment to a preserved legacy receipt. Use stored original facts and explicit compatibility adapters. Check balances, source links, dates, tax and cost attribution after each operation; matching migration-day totals is insufficient.

## 9. P6 — upgrades, recovery and migration between editions

**Work packages**

- **P6.1 Rehearsals:** exercise upgrade of old Solo books, Team databases, customised installations and supported backup versions on clean copies. Use the full P0 feature matrix, including mixed client/server versions, interrupted upgrades and old offline clients reconnecting.
- **P6.2 Recovery:** verify pre-cutover restore and post-cutover forward recovery. Version checks prevent an older executable writing an incompatible schema. A restore after new transactions requires an explicit recovery/replay procedure; simply downgrading the binary is not a rollback strategy.
- **P6.3 Solo-to-Team:** transfer a complete book with original IDs/numbers, attachments, customisations, history and opening layers; reconcile before activation. Define the handover point, source-book identity, migration generation, crash-safe resumption and retained read-only controlled Solo copy. Team rejects stale-authority submissions. An older executable or restored backup that stays offline cannot be remotely revoked: any divergent local postings require explicit reconciliation before import and must not silently become shared official history. Ordinary Team disconnection must not convert the book into independently posting Solo mode.
- **P6.4 Historical import:** implement the P2.4 contract as a constrained import path, preserving approved source documents and posted facts instead of replaying them under current pricing/tax/cost rules. Stage references and validate in sets, commit bounded restartable batches, retain original costs plus separate close adjustments and classify exceptions. Prove opening-only/full-history modes cannot double-count the same stock or financial movements. Exercise ACC-08, then benchmark the complete reconciled process on representative synthetic/authorised test copies.

**Outputs:** rehearsed migration runbooks, compatibility manifest, recovery procedures, reconciled reports and support diagnostics.

**Exit:** no unexplained before/after financial or quantity differences; interrupted transfer resumes once; old clients either interoperate within the supported contract or stop safely with a clear upgrade message. After a restore, Team devices reconcile against the recovered server using the established recovery protocol. Solo restores work with local files and required locally held recovery material while offline.

Restore a pre-migration Solo backup after the book has moved to Team, create a local transaction, then attempt reconnection/import. Verify that stale lineage is detected, no duplicate or unauthorised official posting is accepted, and the local transaction remains available for explicit reconciliation. Repeat the P5 mixed-history lifecycle cases on upgraded books and through the Solo-to-Team handover.

Historical-import acceptance requires balanced and source-reconciled vouchers, party/tax balances, physical quantities, financial stock, interim accounts, original and adjusted COGS, cost layers and settlement/source-line links at agreed cutoffs. Include fully sold items with later expense adjustments. Re-run and interrupt batches without duplication; detect changed source snapshots rather than mixing incompatible extracts. After import, pay an old invoice, return old goods, reverse an old posting and adjust a preserved receipt with verified results. Record extraction/mapping/validation/write/reconciliation timing and resource use; propose a measured workload-specific throughput budget and verify it before production use. Data-model resemblance alone is not a performance result.

## 10. P7 — device, pilot and release

**Work packages**

- **P7.1 Devices:** run installation, upgrade, performance, accessibility, printing and recovery on the declared platform/device matrix. A container build is not device acceptance.
- **P7.2 Pilots:** observe an owner-managed Solo business completing its normal work offline and a Team business using concurrent shared posting. Include a simple Team profile. Run month-end/report reconciliation and the late-cost example where relevant to the pilot.
- **P7.3 Rollout:** release to a controlled cohort, monitor agreed operational measures, review evidence and expand. Keep package versions and recovery instructions attached to each release. Retire legacy code only after all mapped functionality and supported upgrade paths have a verified replacement.
- **P7.4 Accountant review:** have the pilot reviewer explain a stock shortage, supplier-cost correction, write-down and stock-to-GL reconciliation from the documents and reports. Record whether the reasons, accounts, cutoffs, original costs, subsequent adjustments and unresolved estimates are understandable, while an ordinary Solo operator can use the default view without opening cost detail. Validate the applicable accounting policy; do not equate matching an AX journal count with correct accounting.

**Exit:** Kevin records business acceptance against the preservation matrix; unresolved defects are explicitly assessed against the release's scope. Existing commercialisation requirements remain linked and must have evidence. The architecture project does not declare signing, fiscal approval, provider integration, production recovery or customer acceptance complete merely because development tests pass.

## 11. Evidence, CI and implementation control

Each work package records:

| Evidence field | Required content |
| --- | --- |
| Identity | Phase/work-package ID, owner, date, exact Core/Hub/backend/kernel revisions |
| Scope | Features/editions affected, supported prior versions and relevant known limitations |
| Data and expectations | Fixture/book version, independent expected results, report cutoffs and policy version |
| Execution | Commands/scenarios, environment/device, results and failure artefacts |
| Reconciliation | Before/after totals, source-line checks, metadata/numbering continuity and explained differences |
| Recovery | Interruption points exercised and permitted recovery route |
| Acceptance | Reviewer, product decision where needed, remaining work and release eligibility |

Reuse shared accounting fixtures and add cases where changed semantics require them. Keep independent calculations for new rules; parity with two implementations of the same mistake is insufficient. Maintain exact cross-repository pins and versioned wire/metadata contracts.

Use targeted CI for affected components and cache dependencies. Documentation-only changes need document/link checks. Changes touching amounts, costing, posting, persistence, migrations, permissions or sync require the applicable invariant and PostgreSQL/SQLite integration suites. Run the full cross-repository suite for release candidates and materially shared-contract changes. Native targets need build coverage when shared bridge/packaging changes; release acceptance needs actual devices. Avoid duplicate expensive suites on unchanged commits without a reason.

Implement one bounded work package at a time. Its completion report states the behaviour changed, preserved features, exact evidence, remaining limitations and next eligible package. Do not add a new module, general plugin runtime or new frontend merely to progress this plan.

No calendar duration or completion percentage is asserted. After P0/P1, estimate the remaining packages from measured implementation and migration effort, available staffing and the chosen pilot scope. Keep design, automated evidence, device evidence and customer acceptance as separate status fields.

This programme does not amend the separately agreed current AX-to-ERPNext migration strategy. Its stock reconciliations used for migration valuation are not reclassified as physical counts, and changing on-hand value alone is not accepted as proof that historical COGS agrees. Atlas's new accounting policies and importer are future implementation work, never a P0 production change.

## Source baseline

- [Core architecture](https://github.com/KevinBusuttil/mercantis.core.flutter/blob/2ab94efb9e78b3e66b7229c002b30e70761f1bc4/ARCHITECTURE.md)
- [Backend posting implementation](https://github.com/KevinBusuttil/neuradix-atlas-team-backend/blob/9778d33a0e4414bb389f26af1bfb027fb1b8f9dd/src/posting/engine.rs)
- [Posting schema](https://github.com/KevinBusuttil/neuradix-atlas-team-backend/blob/9778d33a0e4414bb389f26af1bfb027fb1b8f9dd/migrations/0002_postings.sql)
- [Fulfilment conversion](https://github.com/KevinBusuttil/mercantis.hub.flutter/blob/08a7b91108c3273cc142dd31c5944a9ed177ef5a/lib/modules/selling/hub_document_conversion.dart)
- [Team posting authority](https://github.com/KevinBusuttil/mercantis.hub.flutter/blob/08a7b91108c3273cc142dd31c5944a9ed177ef5a/docs/team/TEAM_POSTING_AUTHORITY.md)
- [Team scope and pilot](https://github.com/KevinBusuttil/mercantis.hub.flutter/blob/08a7b91108c3273cc142dd31c5944a9ed177ef5a/docs/team/TEAM_1_0_SCOPE_AND_PILOT.md)
- [Commercialisation status](https://github.com/KevinBusuttil/mercantis.hub.flutter/blob/08a7b91108c3273cc142dd31c5944a9ed177ef5a/docs/release/COMMERCIALISATION_STATUS.md)

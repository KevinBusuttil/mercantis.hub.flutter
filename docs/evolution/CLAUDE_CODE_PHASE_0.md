# Claude Code prompt — Atlas evolution Phase 0

Updated 31 December 2026 for architecture revision 0.9 and plan revision 1.7.

Use the following prompt in a Claude Code session with `neuradix.atlas.team.flutter` as the coordinating repository, access to the Team backend and the Solo companion checkout. Read the M0 consolidation evidence first; do not repeat the merge.

---

Execute **the Team-scoped Phase 0 baseline first**, following the current [Team delivery plan](../team/TEAM_FIRST_DELIVERY_PLAN.md). Preserve the working Atlas baseline and keep deferred Solo work explicit. Carry out the inventory, reference-book work and compatibility assessment; do not stop at proposing a plan. Do not start Phase 1 or refactor the ERP.

## Repositories and authoritative instructions

Work across:

- `KevinBusuttil/neuradix.atlas.solo.flutter` — complete local/offline owner application and canonical evolution documents.
- `KevinBusuttil/neuradix.atlas.team.flutter` — complete Team application, business/finance interfaces and an identical versioned shared plan.
- Legacy `mercantis.core.flutter` / `mercantis.hub.flutter` — historical source references only; integrated runtime code is now inside each app.
- `KevinBusuttil/neuradix-atlas-team-backend` — Rust Team authority, posting and PostgreSQL.

Read applicable `AGENTS.md`/`CLAUDE.md` instructions, then Team's identical shared documents:

1. `docs/evolution/BTL_Rust_ERP_Architecture_v0_1.md` — architecture revision 0.9, especially sections 1.1, 2.1–2.5, 6.1–6.3, 7.1–7.2 and 10.1–10.6.
2. `docs/evolution/Neuradix_Atlas_Evolution_Implementation_Plan.md` — plan revision 1.7, P0.1–P0.7 requirements, R01–R15, M01–M06, N1–N5, C01–C10 and later-phase boundaries.
3. `docs/evolution/README.md` and the companion repository guides.
4. `docs/evolution/ACCOUNTING_BASELINE_CASES.md` — retained ACC-01–ACC-09 requirements and current ownership.
5. Existing commercialisation plan, Team posting-authority policy and release evidence relevant to the baseline.

Refresh current default-branch revisions and actual pinned dependencies. Record both; do not substitute historical hashes from the architecture or assume a pending status in an old document is still accurate. Preserve concurrent/uncommitted work. Use an isolated worktree or branch `docs/atlas-evolution-p0` from each relevant current default branch; reuse an existing task branch only after inspecting its ownership and contents.

## Current priority and scope

Team and its backend are the active workstream. Revalidate Team company/device
setup, supported command routes, roles, posting, reports, sync, protocol pairing
and recovery against the pinned backend using the existing disposable test
harness. Prioritise Team operational and accountant/CFO workflows. Complete the
next increment in `TEAM_FIRST_DELIVERY_PLAN.md`; do not launch Solo-only UX,
user-observation, pilot or embedded-host work during this increment.

Keep the shared-source preservation inventory and applicable Solo regressions.
The Solo-specific field work below describes deferred requirements, not a reason
to block the Team-scoped report. Missing Team integration evidence stays open.
Report Team baseline readiness separately from the full P0 programme, which
remains incomplete while its required Solo evidence is deferred. Do not remove
financial, recovery or compatibility obligations to shorten the baseline.

## Firm product boundaries

Preserve all existing functioning features in their current editions, including optional and specialised modules, customisations, supported currencies/UOMs and both FIFO and moving average. Keep Flutter and existing familiar workflows.

Solo must remain simple, standalone and fully usable offline for its supported local business operations. No mandatory backend, container, cloud account, online subscription/licence check or recurring connectivity. Installed rules, definitions and required print assets belong locally. Optional email delivery, online payments, remote AI and other external services may need connectivity but must not block local bookkeeping, reporting or recovery.

Team adds collaboration, not compulsory ERP complexity. Preserve its server-authoritative official posting and the specific existing offline POS confirmation exception. Ordinary Team drafts must not gain independent official posting authority.

Measure current compliance with these requirements honestly. An unmet target is a recorded finding, not permission to repair it during P0 or to claim it already works.

The agreed target retains stock origins, quantity/stage events, value entries and allocations internally. Users work with Goods received/delivered, Invoices, Credit notes, Payments and Cost adjustments. Goods movement, invoicing and later cost allocation are separate facts even when one simple action posts several of them. It also distinguishes Stock Count, Cost Adjustment, Stock Write-down, Period-end Review and Opening Stock / Migration. Preserve current behaviour while assessing these targets: do not introduce new postings, force a different costing method, rewrite history or require extra order/dispatch forms, approval users or a manual inventory-close batch for ordinary Solo work. New supported calculations and accounting reports must ultimately work locally and offline as well.

## P0.1 — feature and behaviour inventory

Inspect registered modules/DocTypes, screens/routes, commands, services, tests and reports in both integrated applications and the Team backend. Cover every discovered feature, including specialised workflows, imports/exports, templates, custom fields, automation, numbering, attachments, backup/restore, sync, permissions and edition transitions. Separate Solo and Team evidence.

Create a preservation matrix with stable feature IDs and columns for edition, user entry point, owning repository/component, code references, execution/evidence IDs, status, known limitations, future replacement phase/work package and required preservation case. Use statuses such as verified working, implemented but unverified, limited, unfinished, blocked and not applicable. A button or declaration is insufficient evidence of an operational flow.

Record setup, mandatory fields and actions for representative simple Solo and simple Team journeys. These become the baseline for detecting added complexity. Identify presently unrouted Team flows without describing them as working. Cross-link existing release gates rather than maintaining a conflicting copy of their status.

## P0.2 — reproducible reference books and results

Use synthetic data and existing fixtures. Do not retrieve, commit or modify real customer/production books. Use disposable local databases and explicit task-owned paths; do not run reset/restore scripts against an existing service or database.

Reuse the shared accounting fixtures and existing acceptance tests. Add minimal baseline-only fixture generators, capture utilities or tests where necessary; do not change production behaviour or weaken existing assertions.

Build an indexed reference set covering representative supported sales, purchases, receipts/deliveries, payments, settlements, returns, stock, journals, tax, UOM/currencies, customisation and recovery. Include specialised flows where working, and identify any coverage still owed. Include repeated item lines and transactions across reporting cutoffs to expose current relationship/reporting behaviour.

For each reference case capture exact inputs, configuration/policy, source revisions, invocation, raw stored outputs, original IDs/numbers, expected results and their derivation. Distinguish observed output from independently calculated expectations; old-engine parity alone is not proof of correctness. Retain the original numeric representation and document existing floating-point/rounding limitations. Normalise volatile fields only in a separate comparison view, retaining raw evidence.

Produce machine-readable reconciliation baselines where execution is possible: GL by account/period, AR/AP by party, settlement/outstanding amounts at defined dates, tax totals, stock quantities/value, numbering and relevant metadata/attachment state. Specify effective-date versus recorded-time cutoffs. If an as-of report is unsupported, record that limitation instead of presenting a theoretical result as application output.

Document future mixed-history cases: paying a legacy invoice, reversing an old posting, returning pre-cutover goods and adjusting a legacy receipt's cost. P0 captures current behaviour and required evidence; it does not implement new adjustment logic.

## P0.3 — compatibility and offline baseline

Record exact repositories, branches/SHAs, dependency pins, toolchains, API/protocol versions, schema/migration versions, backup formats and metadata formats. Record a shared kernel/native bridge as absent if not yet present. Map persisted shapes, command ownership, customisation storage and client/server compatibility relevant to later migration.

Assess Solo disconnected operation separately for first launch after complete installation, an established book, cold restart, supported local transactions/reports, PDF/local printing, import/export and local backup/restore. Record OS/device/peripheral assumptions and optional external-service behaviour. Do not equate container tests or a warm cache with physical-device or offline-first-use evidence.

If tooling, repository access or devices are unavailable, finish independent inspection and executable work, record the missing evidence and exact next commands, and leave the affected criteria unverified. Do not fabricate runs or mark P0 complete.

## Accounting, stock and import evidence — part of P0.2

Use `ACCOUNTING_BASELINE_CASES.md` for ACC-01–ACC-09, together with the current plan's return, mixed-order and closing cases. Cover direct and separated sales; partial/multiple deliveries and cross-period invoicing; late cost changes and returns; count differences with intervening movements; cost adjustments when no stock remains; write-downs/reversals; period review and stock-to-GL reconciliation; and historical import continuity.

For each case, record separately: **observed baseline**, **independent expectation under the current policy**, and **target requirement/gap**. Run the existing supported flow where possible. If a target is absent, document the intended journal/quantity relationships and later owner without implementing it or presenting a theoretical journal as executed output. Do not insist on ten rather than six GL lines: verify economic events, dates, source allocations and amounts. Same-day totals alone do not prove that physical/financial history was preserved.

Inspect how invoice quantities map to physical movements and interim vouchers, whether partial invoicing clears original interim amounts, and whether later cost settlement is distinct from financial invoicing. Include permitted invoice-before-movement flows where supported. Record the current FIFO and moving-average rules independently. The 100-unit receipt at €10, 60-unit issue, then €12 supplier cost produces the target €80 inventory / €120 COGS adjustment only under the FIFO fixture assumptions in the architecture; do not impose it on another policy or historic book.

For ACC-09, map where original physical cost, original financial cost and individual adjustment/reversal history are stored for each applicable movement and allocated quantity. Capture source links, exact amounts/currency, quantity, effective/recorded dates, policy, adjustment basis and GL voucher/posting status. Distinguish zero cost, an absent/not-applicable stage and unavailable legacy history; do not fabricate missing data. Record whether summaries retain sufficient detail for original/as-of/latest results and whether provisional adjustments are absorbed without being counted again on financial update.

Use architecture section 7 and the retained accounting baseline's synthetic examples: physical €1,000, financial €1,200, later adjustment €100 gives €1,300; the separate partial variant with 40 units invoiced at €12 and 60 still at €10 gives €1,080. Add sequential dated adjustments/reversal, cutoffs before invoicing and before a later adjustment, and genuine zero-cost cases. A receipt-only cutoff must use the applicable provisional basis rather than a future invoice cost. Execute only current supported paths and record future requirements as gaps, never as fabricated test results.

Assess the current normal cost view and any detail view separately. The target requires cost history internally even when hidden in the UI: default current cost/value and a provisional indicator, with authorised optional detail for original amounts, dates and adjustments. Record whether visibility changes affect capture, calculations or exports, and whether supported history/report viewing and local backup/restore work offline. If the view, history or offline path is absent, document that gap and its later owner. Do not add columns, a new schema, adjustment logic or UI during P0.

For stock counts, record count cutoff, movement handling, baseline revalidation, valuation basis, gain/loss accounts and preservation of unaffected layers. Use the isolated 100-to-98 units at €10 example: shortages debit €20, inventory credit €20. Keep a cost correction or write-down separately explained. Assess write-down/allowance and reversal behaviour, including retention of underlying cost, applicable limits and later sale/disposal without duplicating the loss.

Describe a CFO-readable stock roll-forward and reconciliation to the correct GL accounts at a common scope/cutoff. Identify interim, transit, allowance and unresolved estimated-cost components where applicable, plus COGS changes on fully sold items. Show source/reason, before/after quantity and value, dates and debit/credit effects where current output supports them. Unsupported report columns remain a target specification; do not build a replacement report or add balancing journals in P0.

Map existing import provenance, original vouchers/cost adjustments, remaining layers, retry keys and post-import payment/return/reversal support. Distinguish opening-only from full-history imports. If a supported import/bulk path exists, measure it only on task-owned disposable synthetic data, with exact inputs and reconciled outputs. Record hardware, workload size, extraction/mapping/validation/write/reconciliation times, reconciled documents/vouchers per hour and ledger rows. Otherwise record the missing path and future benchmark contract. Do not implement an importer, use client books, change dependencies, optimise production code or promise a migration duration. This product baseline does not alter any separately agreed customer migration strategy.

## P0.4 — source-neutral adoption contract

Specify the migration profile, opening/history boundary, source identities and precision, expected-report basis, dependency coverage and adapter capability matrix using synthetic source packages. Keep opening, reference-only dependencies and period activity distinct. Record original values and already-posted GL ownership; import must not become replay under current posting rules. Document changed/backdated/reversed source events, checkpoints and restart requirements. This is a contract and evidence exercise: the importer is P2.4 and operational handover rehearsal is P6.4, not P0 runtime work.

## P0.5 — product and customer boundaries

Classify requirements as shared core, configurable capability, source adapter or customer extension. Define at least two independent synthetic book/profile fixtures and a fresh book with no legacy adapter. Check current code for customer identities, account mappings or dates embedded in core behaviour and record findings without rewriting the engine. Keep real customer data, source mappings, migration dates and operational handover plans out of shared repository evidence. Customer projects can prepare their own authorised snapshots independently.

## P0.6 — language, returns and mixed-order baseline

Create a business vocabulary from architecture section 2.1. Inventory current labels and journeys for direct and separated goods/invoice actions, sales/purchase returns, price-only credits, refunds and mixed-sign sales orders. Record original-source selection, independent goods/credit/payment progress, cumulative limits, costing versus credit amount, fiscal document mode and edition/channel limitations. Do not silently rename stored fields or alter document semantics.

Classify every R01–R15 and M01–M06 case against current code and available execution. Cover return-before-invoice with and without a deposit; goods-first, credit-first and combined paths; paid and part-paid originals; damage, UOM, tax/currency and return reversals. Keep +sale and -return lines on the same normal order, including repeated items and zero-net headers. Expected returns create no stock availability; gross movements and credits cannot be replaced by an item/header net total. Supported mixed invoices and separate invoice/credit documents must each have one accounting owner. Do not force two sales orders as a workaround for an unimplemented path: record the gap.

N1–N4 supply independent numeric expectations. Observe current behaviour where supported; record a missing path and its P2.5/P3.5–P3.6/P4.6–P4.7/P6.5 owner. Record operator/accountant comprehension separately from posting correctness. P0 does not implement these return workflows or require all future paths to pass before its baseline can be completed.

## Stock closing evidence — P0.2 and P0.6

Use architecture section 7.2 and plan N5/C01–C10. Capture the ordinary stock ledger, value entries, original movement/source-line and cost-source references, exact GL entry IDs and amount allocations, close run/batch/checkpoint, effective and recorded dates, original/before/adjustment/after basis, filters/exports and reversal history. Record whether quantity-zero or fully consumed origins are omitted, whether original rows are overwritten, or whether the only visible change is in GL. These are findings to classify, not reasons to build a new close engine or inquiry during P0.

For N5, the three original rows are +20/+€200, -10/-€100 and +2/+€16. The older return has €8 source cost and does not share the new receipt's freight. After the €160 customer payment has been matched, before-close stock is 12 units/€116 and net COGS is €84. A separately recorded €40 freight payable is awaiting cost allocation. The future close appends quantity-zero +€40 and -€20 value rows in one atomic batch, with exact GL links: Dr Inventory/Cr Freight pending €40 and Dr COGS/Cr Inventory €20. After is 12 units/€136, COGS €104, gross profit €56 and customer outstanding zero. No second freight payable, stock movement or payment allocation is created. The €156 subtotal between the value rows is arithmetic inside the batch, not a separately committed balance.

Classify C01–C10, including a no-adjustment rerun even under a new run ID, a second new €20 charge producing €146 stock/€114 COGS, historical and same-date report bases, consolidated GL allocations, partial run failures, reversals, zero-on-hand cases and offline/restore continuity. Test only existing supported behaviour. Preserve original, independent expectation and future gap as separate evidence fields. P2.6/P3.7/P4.8/P6.6 own later storage, posting, presentation and recovery. Stock closing is not made a mandatory monthly operator task.

## P0.7 — Solo owner usability and accountant handover (deferred)

Retain the requirements and current code/export findings now; defer dedicated
Solo user sessions until Solo is reprioritised. Team usability and reconciled
reports required by its declared scope are assessed in the active Team baseline.
When Solo observation resumes, use the following acceptance standard.

Solo targets business-minded people with no finance training. Observe representative
owners completing standard setup, an invoice, money received, a bill/expense,
payment, a correction and accountant-report preparation. Use only the app's
own guidance; a finance person must not be required. Record assistance, confusing
terms, unnecessary choices and what an accountant receives. Distinguish this
observed evidence from developer/widget tests and from future UI proposals.

Inspect the current export's reporting basis: transaction dates do not currently
make every summary a period report. Classify the missing period-qualified report,
source-document, attachment and reconciliation requirements for P4.10. Preserve
current working exports; do not claim a complete handover from a simple button.
If representative users are not available, finish the independent baseline work
and mark the user observation evidence pending.

## Deliverables and execution limits

Coordinate current baseline results under Team `docs/evolution/phase-0/`, with links from Solo where relevant. Keep the shared architecture and plan copies identical. Solo-only evidence files below may explicitly record deferred work:

- `TEAM_ACCEPTANCE_BASELINE.md` with current app/backend/pin evidence, command/report routes, integration results and classified Team RC/GA gaps.
- `FEATURE_PRESERVATION_MATRIX.csv` with a readable summary.
- `BASELINE_MANIFEST.json` with versions and compatibility findings.
- `REFERENCE_BOOKS.md` plus indexed, reproducible synthetic inputs and machine-readable results where available.
- `SOLO_OFFLINE_BASELINE.md` with evidence, limitations and device checks still owed.
- `ACCOUNTING_AND_STOCK_BASELINE.md` with ACC-01–ACC-09, R01–R15, M01–M06, C01–C10 and N1–N5 evidence/gaps; cost/adjustment mappings, original/before/after and GL traceability, policy/document mode, vocabulary and optional-detail/offline findings.
- `ADOPTION_CONTRACT.md` with synthetic profiles, source/package dependencies, original posting ownership and adapter support boundaries.
- `PRODUCT_BOUNDARY_MAP.md` with core/capability/adapter/extension ownership, independent profile cases and customer-specific findings kept separate.
- `PERFORMANCE_BASELINE.md` with existing-path measurements or explicit unavailability and a reproducible future benchmark specification.
- `OWNER_USABILITY_BASELINE.md` with participant profile, attempted tasks, help required, confusing terms and unverified cases.
- `ACCOUNTANT_HANDOVER_BASELINE.md` with available reports, date/balance basis, source records and P4.10 gaps.
- `P0_REPORT.md` with findings, checks executed, pre-existing failures, open evidence and next eligible work.

Keep executable fixtures/utilities in the appropriate repository's established test/tool locations and link them from the index. Avoid large opaque generated databases or duplicate source copies. Every evidence record identifies its command, environment, revision, result and feature/case ID.

Run relevant existing tests locally, in bounded groups, and verify any added capture utilities. Use available caches. Do not dispatch CI, run a full platform build matrix, change workflow configuration or upgrade dependencies merely to produce this baseline. Record failed pre-existing tests without fixing production code in this phase.

The Team-scoped increment is ready only when its required Team execution evidence and compatibility inventory are obtained, current gaps are classified and the next Team blocker is selected. Solo-only observations and rollout remain deferred; that does not make full-program P0 complete.

Full-program P0 is complete only when discovered features are classified, representative supported flows have reproducible executed baselines, compatibility/persisted formats are identified, ACC-01–ACC-09, R01–R15, M01–M06 and C01–C10 each have an honest evidence/gap classification, N1–N5 have independent expected results, P0.4–P0.7 have their contract/boundary/vocabulary and owner-usability outputs, and findings/limitations are distinguished from regressions. A documented future feature gap does not require implementing that feature to finish P0; missing required execution evidence for existing representative flows remains open. Keep broader device/pilot acceptance separate. No live-data migration, new import engine, change to financial calculations, new schema, engine extraction, UI replacement, feature removal, production deployment or automatic progression to P1 is authorised by this prompt. An existing import exercised on disposable synthetic fixtures is baseline evidence only.

Commit meaningful task changes and open draft PRs in repositories that changed, with a coordinating Team report linking them. Do not merge or push directly to main. Continue routine work without asking for repeated confirmation; stop dependent work only for a material unresolved requirement or unavailable necessary access, and record the precise constraint.

Finish with changed files/PRs, evidence actually obtained, remaining gaps, Team baseline ready/incomplete, full P0 complete/incomplete with reasons and the deferred Solo list, and the next bounded work package. Do not give unsupported completion percentages or claim release readiness.

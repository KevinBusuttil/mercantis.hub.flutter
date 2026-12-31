# Accounting baseline and retained controls

31 December 2026 · Companion to architecture revision 0.6 and plan revision 1.4

These requirements were already present in the repository's architecture revision 0.4 and plan revision 1.2. They remain part of the target design; this document preserves their detail while the main documents expand returns, mixed orders and stock closing. No implementation or test completion is claimed. Work-package ownership below uses the current plan; the ACC case identities are unchanged.

Read the [architecture](BTL_Rust_ERP_Architecture_v0_1.md), [implementation plan](Neuradix_Atlas_Evolution_Implementation_Plan.md) and [Phase 0 prompt](CLAUDE_CODE_PHASE_0.md) together. Architecture sections 2.1–2.2 govern user-facing wording and simple actions; sections 6.2–6.3 govern returns/mixed orders, and section 7.2 governs visible closing entries. Internal physical/financial terms below describe domain facts, not choices users must learn to operate the application.

## Baseline case catalogue

Use synthetic books with invented business identifiers. Do not copy client ledgers, vouchers or the private migration conversation into the repositories. Monetary examples below are controlled fixtures, not a claim that source-company transactions were independently verified.

| Case | Required baseline and target contract | Later owner |
| --- | --- | --- |
| ACC-01 Direct and separated sale | Compare one-action sale with delivery then invoice on the same day. Capture quantity, interim/final vouchers, receivable, tax and cost. No duplicate stock issue. Preserve separate source events where they exist; journal-line count is not a correctness measure. | P2.1 / P3.3–P3.4 / P4.6 |
| ACC-02 Partial and cross-period invoicing | Deliver before a period cutoff, invoice partly afterwards; include repeated items and allocations across multiple deliveries/receipts. Clear only original interim amounts for invoiced quantities, including final rounding residuals. Record permitted invoice-before-movement behaviour separately. | P2.1 / P3.3–P3.4 |
| ACC-03 Late cost and return | Use the architecture section 7 actual-cost example: receive 100 at €10, issue 60, invoice at €12; then return goods with traceable original and adjusted cost. Specify moving-average expectations independently under the preserved policy. | P3.2–P3.3 / P3.5–P3.7 |
| ACC-04 Physical count | 100 units at uniform €10, 98 counted: quantity -2, inventory -€20, shortages expense +€20. Include positive differences and a movement during counting; record cutoff/revalidation rules and valuation basis without replacing unaffected layers. | P3.1–P3.3 / P4.6–P4.7 |
| ACC-05 Cost change with no stock remaining | Invoice/charge arrives after the relevant goods have all been sold. Capture the policy's expense/settlement effects with zero physical movement; do not create stock merely to record the value correction. | P3.3 / P3.7 |
| ACC-06 Write-down and reversal | Retain quantity and underlying cost; distinguish write-down expense/allowance from purchase-cost correction. Derive reversal limits and later sale/disposal treatment without expensing the same loss twice. | P3.2–P3.3 / P4.6–P4.7 |
| ACC-07 Period review and GL bridge | Explain stock value movements and reconcile inventory, interim/clearing and allowance components to their GL accounts at a defined scope/cutoff. Show unresolved estimates, closed-period corrections and original/as-of/latest cost separately; no unexplained balancing plug. | P3.3 / P3.7 / P4.7–P4.8 |
| ACC-08 Historical import and continuity | Define preservation of vouchers, dates, source IDs, original costs, close adjustments, settlements and remaining layers. Record existing import/retry behaviour where available and requirements for later payment, return, reversal and cost adjustment. Distinguish opening-only from full-history imports. | P2.4 / P3.4 / P6.4–P6.6 |
| ACC-09 Cost history and optional detail | Capture physical cost, original financial cost and individual dated adjustments. Cover full/partial invoicing, sequential adjustments/reversal, zero versus absent cost, GL posting status, as-of versus latest views and unknown legacy history. Detail visibility must not change capture/calculations or offline operation. Use architecture section 7's €1,000 / €1,200 / €100 and partial €1,080 examples under their stated assumptions. | P2.2 / P2.6 / P3.2–P3.3 / P3.7 / P4.7–P4.8 / P5.3 |

For every case, distinguish **observed baseline**, **independent expectation under the current policy**, and **new target requirement**. Execute supported cases using the current engine; unsupported target paths remain explicitly unimplemented with documented expectations. A missing future feature does not require implementing it to finish P0. Missing execution evidence for an existing representative supported flow remains an open P0 criterion. Static analysis, expected journals and real test results are different evidence types.

The performance baseline records workload shape, source revisions, hardware, dataset size, elapsed extraction/mapping/validation/write/reconciliation time, reconciled business documents/vouchers per hour, ledger rows and resource use where measurable. Reuse an existing safe path; do not benchmark production or infer throughput from an in-memory unit test. No numerical target or completion time is invented when a runnable import path is absent.

## Movement, invoicing and subsequent cost

Keep these economic events separate internally, with simple user journeys. They are separate facts even when one user action performs several of them:

- **Physical movement:** record what was received or delivered, when, where and against which source line. Change physical quantity once.
- **Financial invoicing:** allocate invoice quantities to the relevant receipt/delivery lines. Invoicing an already posted physical movement must not receive or issue that quantity again. Support partial quantities, multiple deliveries/receipts per invoice and repeated items without losing line identity. Model permitted invoice-before-movement flows explicitly; do not impose a new universal order of steps on existing supported workflows.
- **Cost settlement or adjustment:** retain the original value and record later dated adjustments against the affected receipt, issue or allocation. Financially invoiced does not necessarily mean finally costed. A later supplier charge or settlement must not require recreating the sale, changing physical quantity or overwriting its original posted cost.

Where the configured workflow uses interim accounting, support received-but-not-invoiced and delivered-but-not-invoiced balances. The invoice clears the **original interim amounts for its allocated quantities**, then records the applicable financial effects. Physical and financial costs can differ; preserve both and their explanation. A partial invoice must not reverse the entire receipt/delivery voucher. Rounding residuals must clear deterministically when the remaining quantity is invoiced. Corrections retain explicit links to the original postings and their reversals.

Use versioned posting policies for accounts, interim postings, revenue/expense recognition, tax timing and cost attribution. Invoice date alone is not a universal recognition rule. Preserve the policy and account identities used at posting. The selected FIFO/moving-average method and settlement cadence are separate from physical/financial event separation; copying AX's journal pattern alone does not reproduce its costs. Do not silently switch existing books to a new method or make manual periodic costing mandatory merely to resemble AX.

For a direct Solo sale, a single **Post** action may commit physical movement, invoicing and payment effects atomically, without an order, dispatch form or user-managed interim stage. A separated workflow retains its own events and vouchers. Equal dates or a net-zero interim balance do not authorise collapsing imported historical vouchers or losing their audit trail. The same calculation and posting rules must be available locally without a service dependency.

### Mandatory internal cost history

Every applicable stock movement and financially allocated quantity must retain three distinct kinds of information. These are required domain facts, independent of whether the UI shows their details:

| Internal fact | Meaning | User-facing detail label |
| --- | --- | --- |
| Physical cost | Cost recorded at the physical receipt/issue, often provisional; retain the original amount used at that event | Cost at receipt/delivery |
| Original financial cost | Stock cost originally recorded on financial update; for a sale this is inventory/COGS cost, not sales revenue or the customer invoice total | Originally posted stock cost |
| Adjustment history | Individual later changes to the applicable cost basis, with source, date, allocation and accounting effect | Subsequent cost adjustments |

Financially updated does not mean paid or finally costed. Keep movement, invoice and cost-settlement states distinct. Retain the amount and its quantity, currency, policy version, source line and effective/recorded dates. Record whether each effect was actually posted to the GL and its voucher; a provisional management value must not be presented as a GL balance.

Store original facts and individual adjustment records durably. Each adjustment has an identity, signed amount, affected movement/quantity and cost basis, reason/source, effective posting date, recorded timestamp, policy version and voucher or explicit non-GL status. Corrections use linked reversal/correction records. Record how a provisional adjustment is cleared or absorbed at financial update so it is not counted again. A cumulative adjustment total may be cached, but cannot replace the underlying history or be an independently editable authority. Ordinary relational records are sufficient; reproducing AX's exact columns is not required.

Determine applicability from events, statuses and allocated quantities, never from whether an amount is non-zero. Zero is a valid cost; a stage that has not occurred or does not apply is explicitly distinguished. When physical and financial updates occur together, they can share the same operation/reference and amount without extra vouchers or user steps. Preserve the stage meanings.

Evaluate stages and allocated quantities as of the selected cutoff, not from today's invoice status. For a quantity financially updated by that cutoff, cost is its original financial cost plus the applicable adjustments posted through that cutoff. A view of what was known at an earlier time additionally filters recorded timestamps. For an uninvoiced quantity, use its applicable provisional basis. Never add the historical physical cost again for quantities already financially updated. Partial invoices require quantity-level allocation: original physical cost and the remaining uninvoiced physical balance are different measures. Write-downs/allowances remain separately identified so underlying cost and net carrying value reconcile.

**Reference examples:** assume one receipt, no issues, tax or write-downs, and fully attributable costs. Receive 100 units at provisional €10: original physical cost €1,000. Invoice all 100 at €12: original financial cost €1,200. A later valid cost adjustment of €100 produces adjusted cost €1,300; the earlier €1,000 remains history, not another asset. In a separate partial-invoice variant, only 40 units are invoiced at €12 and 60 remain at provisional €10: current cost is €480 + €600 = €1,080. The report must not add the entire original €1,000 to the €480. Add dated adjustment/reversal and genuine zero-cost cases to the acceptance evidence.

These facts must survive export, backup/restore and edition transitions. New typed paths must capture them; migration preserves every available source fact and explicitly labels unavailable legacy stages or allocation detail. Do not invent missing history, recalculate old postings or remove an existing usable workflow to manufacture completeness.

### Simple presentation, optional detail

The normal cost view shows one clearly labelled current unit cost/value for its selected date and policy, with a provisional-cost indicator where relevant. Stock controllers primarily see quantities, availability and movement status; authorised users can open the cost history. CFO/accountant views additionally expose the provisional portion, original financial cost, dated adjustments and links to the GL reconciliation. Label any net carrying value after write-downs distinctly from underlying cost.

A **Cost history** detail view uses the labels above and shows source documents, quantities, dates, reasons and vouchers. It must distinguish original, as-of and latest attributed cost; a latest-cost analysis must not silently replace a closed-period financial report. Hiding detail is a presentation preference, separate from permissions: it must not disable capture, change calculations or remove authorised API/export/audit access.

Solo keeps its existing simple actions. Users do not enter three cost figures, create extra documents or run a manual close solely to populate history. Cost capture, calculation, history/report viewing, local export and recovery all execute offline with local storage and installed rules. No Team server, cloud account, recurring licence check or online costing service may become necessary. The same requirements apply to simple Team workflows, with existing server authority retained.

## Distinct stock reconciliation operations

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

### CFO and accountant evidence

Provide a stock value roll-forward explaining opening carrying value, receipts, issues, transfers/production where relevant, count gains/losses, cost adjustments, write-downs/reversals and closing carrying value. Classify each effect once; transfers within the report's scope must not inflate net purchases or losses.

Reconcile inventory detail to the corresponding GL control accounts at the same legal entity, date, valuation scope and reporting basis. Show physical quantity, financial valuation, provisional costs, inventory in transit and received/delivered-but-not-invoiced components where applicable. Map each component to its proper inventory or clearing account; do not assume one stock account should equal every physical-stock valuation report. Reconcile write-down allowances as well as gross cost. Include cost-of-sales adjustments on fully sold items.

Each adjustment exposes source documents/lines, reason, quantity/value before and after, effective date, recorded timestamp, accounting policy, debit/credit accounts, actor and applicable review status. Explain an unresolved difference as an exception; do not generate an unexplained balancing journal merely to make reports agree. Posting to stock control accounts outside the inventory process must be constrained and separately visible in reconciliation.

Solo's ordinary count journey is **Count Stock → Review Difference → Post**. Installed policies and all supported calculations, reports, period review, local output and recovery work offline. Provide account defaults and an understandable posting preview; do not require a separate approver, server, compulsory order/dispatch steps or a manual inventory-close batch to continue ordinary Solo work. Team can enable approval roles and advanced controls without changing the meanings above. Closing a period remains an explicit accounting control; unresolved estimates follow a disclosed policy, not silent historical recalculation.

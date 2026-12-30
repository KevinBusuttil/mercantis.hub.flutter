# Claude Code prompt — Atlas evolution Phase 0

Use the following prompt in a Claude Code session with `mercantis.hub.flutter` as the coordinating repository and access to Core and the Team backend.

---

Execute **Phase 0 only: preserve and establish the working Atlas baseline**. Carry out the inventory, reference-book work and compatibility assessment; do not stop at proposing a plan. Do not start Phase 1 or refactor the ERP.

## Repositories and authoritative instructions

Work across:

- `KevinBusuttil/mercantis.hub.flutter` — coordinating application and canonical evolution documents.
- `KevinBusuttil/mercantis.core.flutter` — metadata, local runtime, storage and Flutter framework.
- `KevinBusuttil/neuradix-atlas-team-backend` — Rust Team authority, posting and PostgreSQL.

Read applicable `AGENTS.md`/`CLAUDE.md` instructions, then the Hub's:

1. `docs/evolution/BTL_Rust_ERP_Architecture_v0_1.md` — architecture revision 0.2.
2. `docs/evolution/Neuradix_Atlas_Evolution_Implementation_Plan.md` — P0 requirements and later-phase boundaries.
3. `docs/evolution/README.md` and the companion repository guides.
4. Existing commercialisation plan, Team posting-authority policy and release evidence relevant to the baseline.

Refresh current default-branch revisions and actual pinned dependencies. Record both; do not substitute historical hashes from the architecture or assume a pending status in an old document is still accurate. Preserve concurrent/uncommitted work. Use an isolated worktree or branch `docs/atlas-evolution-p0` from each relevant current default branch; reuse an existing task branch only after inspecting its ownership and contents.

## Firm product boundaries

Preserve all existing functioning features in their current editions, including optional and specialised modules, customisations, supported currencies/UOMs and both FIFO and moving average. Keep Flutter and existing familiar workflows.

Solo must remain simple, standalone and fully usable offline for its supported local business operations. No mandatory backend, container, cloud account, online subscription/licence check or recurring connectivity. Installed rules, definitions and required print assets belong locally. Optional email delivery, online payments, remote AI and other external services may need connectivity but must not block local bookkeeping, reporting or recovery.

Team adds collaboration, not compulsory ERP complexity. Preserve its server-authoritative official posting and the specific existing offline POS confirmation exception. Ordinary Team drafts must not gain independent official posting authority.

Measure current compliance with these requirements honestly. An unmet target is a recorded finding, not permission to repair it during P0 or to claim it already works.

## P0.1 — feature and behaviour inventory

Inspect registered modules/DocTypes, screens/routes, commands, services, tests and reports in all three repositories. Cover every discovered feature, including specialised workflows, imports/exports, templates, custom fields, automation, numbering, attachments, backup/restore, sync, permissions and edition transitions. Separate Solo and Team evidence.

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

## Deliverables and execution limits

Keep canonical results under Hub `docs/evolution/phase-0/`:

- `FEATURE_PRESERVATION_MATRIX.csv` with a readable summary.
- `BASELINE_MANIFEST.json` with versions and compatibility findings.
- `REFERENCE_BOOKS.md` plus indexed, reproducible synthetic inputs and machine-readable results where available.
- `SOLO_OFFLINE_BASELINE.md` with evidence, limitations and device checks still owed.
- `P0_REPORT.md` with findings, checks executed, pre-existing failures, open evidence and next eligible work.

Keep executable fixtures/utilities in the appropriate repository's established test/tool locations and link them from the index. Avoid large opaque generated databases or duplicate source copies. Every evidence record identifies its command, environment, revision, result and feature/case ID.

Run relevant existing tests locally, in bounded groups, and verify any added capture utilities. Use available caches. Do not dispatch CI, run a full platform build matrix, change workflow configuration or upgrade dependencies merely to produce this baseline. Record failed pre-existing tests without fixing production code in this phase.

P0 is complete only when discovered features are classified, representative supported flows have reproducible executed baselines, compatibility/persisted formats are identified, and findings/limitations are distinguished from regressions. Keep broader device/pilot acceptance separate. No migration, financial recalculation, new schema, engine extraction, UI replacement, feature removal, production deployment or automatic progression to P1 is authorised by this prompt.

Commit meaningful task changes and open draft PRs in repositories that changed, with a coordinating Hub report linking them. Do not merge or push directly to main. Continue routine work without asking for repeated confirmation; stop dependent work only for a material unresolved requirement or unavailable necessary access, and record the precise constraint.

Finish with changed files/PRs, evidence actually obtained, remaining gaps, P0 complete/incomplete with reasons, and the next bounded work package. Do not give unsupported completion percentages or claim release readiness.

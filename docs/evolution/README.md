# Atlas evolution — legacy Hub reference

**Current priority — 31 December 2026:** Team app/backend delivery first.
Follow the [Team delivery plan](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/team/TEAM_FIRST_DELIVERY_PLAN.md); Team RC/GA precede deferred
Solo release work. Preserve shared correctness and Solo's independent/offline,
non-finance-user requirements. This priority change does not complete any
release or device/pilot gate.

This repository retains a snapshot of the revised architecture and plan for
continuity. Maintain the canonical documents in the new Solo repository and
port them to Team. The application code here remains the historical Hub source.

Atlas now has two complete Flutter applications. Each integrates the former
Core runtime/UI and Hub ERP source inside one application package. Solo and
Team have distinct interfaces and installation identities.

| Document | Purpose |
| --- | --- |
| [Architecture](BTL_Rust_ERP_Architecture_v0_1.md) | Revision 0.9: integrated applications, edition responsibilities, Solo's non-finance audience and the wider financial/Rust target |
| [Implementation plan](Neuradix_Atlas_Evolution_Implementation_Plan.md) | Revision 1.7: M0 consolidation, P0–P7 sequence and owner/accountant acceptance |
| [Consolidation status](CONSOLIDATION_STATUS.md) | Imported revisions, implemented code, executed checks and remaining work |
| [Accounting baseline](ACCOUNTING_BASELINE_CASES.md) | Preserved ACC-01–ACC-09, original costs, counts, write-downs and reconciliation |
| [Phase 0 execution prompt](CLAUDE_CODE_PHASE_0.md) | Next bounded baseline task; includes owner usability and accountant handover |

## Repository responsibilities

| Repository | Responsibility |
| --- | --- |
| [Solo](https://github.com/KevinBusuttil/neuradix.atlas.solo.flutter) | Complete local/offline owner app; canonical shared architecture and plan |
| [Team](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter) | Complete collaborative app with business/finance interfaces; identical versioned shared plan |
| [Team backend](https://github.com/KevinBusuttil/neuradix-atlas-team-backend) | Existing Rust/PostgreSQL Team authority and sync service; future shared Rust work |
| Legacy [Core](https://github.com/KevinBusuttil/mercantis.core.flutter) / [Hub](https://github.com/KevinBusuttil/mercantis.hub.flutter) | Historical sources and compatibility reference; new product work belongs in the edition repositories |

Core means `lib/platform/core` and `lib/platform/core_ui` in the integrated apps.
Hub means their ERP modules, workflows and reports. Those internal names and
persisted identifiers remain stable. There is no separately released Dart Core
framework and no additional shared Flutter repository to maintain.

Shared logic is intentionally duplicated in the two edition repositories. Make
paired changes, link companion commits and compare the shared-source allowlist
with `python3 tool/check_shared_sources.py /path/to/companion`. Keep this plan
and architecture identical in both; do not silently fork accounting rules.

## Product acceptance

Solo is for business-minded people without finance knowledge. Daily operation,
setup, corrections and report preparation must not require a finance person.
An accountant later reviews reports; that does not make the accountant a
prerequisite for operating Solo. Use representative non-finance owners to test
this requirement. Optional advanced access must not complicate their default
journey. Solo remains fully local/offline for its supported everyday work.

Team supports fuller business operations and accountants/CFOs while retaining
approachable workflows. Its role/view-specific presentation never grants posting
permissions or bypasses server authority. The established offline POS contract
is retained.

## Next bounded work

Read the consolidation evidence, then execute P0 using the linked prompt across
the two apps and the backend. Capture missing evidence and current usability
gaps before P1. M0 does not complete the entire preservation baseline or the
owner usability requirements. The existing [commercialisation plan](../COMMERCIALISATION_IMPLEMENTATION_PLAN.md)
and [release evidence](../release/SOLO_RELEASE_READINESS.md) retain their gates;
historical results and platform identities in legacy documents must be refreshed
for the new apps. Follow [CI policy](https://github.com/KevinBusuttil/neuradix.atlas.solo.flutter/blob/main/docs/CI_POLICY.md) for proportionate validation.

Keep customer deployment dates, real datasets and source mappings outside these
shared public product documents. Use neutral requirements and synthetic fixtures.

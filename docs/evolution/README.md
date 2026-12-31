# Atlas architecture evolution

This directory is the canonical home of the Atlas architecture evolution documents. The programme evolves the existing Core, Hub and Rust backend while preserving functionality and keeping Solo simple, standalone and fully usable offline.

| Document | Purpose |
| --- | --- |
| [Architecture](BTL_Rust_ERP_Architecture_v0_1.md) | Internal revision 0.4: product guarantees, shared Rust target, storage, authority and migration rules. Original filename retained for continuity. |
| [Implementation plan](Neuradix_Atlas_Evolution_Implementation_Plan.md) | Revision 1.2: P0–P7 work packages, accounting/cost-history cases, preservation requirements and acceptance evidence. |
| [Claude Code Phase 0 prompt](CLAUDE_CODE_PHASE_0.md) | Execute P0 only: inventory, reference books and compatibility/evidence baseline. |

The architecture and plan were initially imported from the 30 December 2026 planning conversation. Architecture revision 0.4 and plan revision 1.2 require physical cost, original financial cost and individual adjustment history internally, with optional UI detail. They retain the agreed accounting lifecycle, separate stock reconciliation operations, CFO reporting and historical-import requirements. The Phase 0 prompt captures baseline evidence and target gaps for these decisions. These documents describe proposed work, not completed implementation. Read the current code and tests before carrying forward a status claim.

## Repository responsibilities

| Repository | Main responsibility | Local entry point |
| --- | --- | --- |
| [Core](https://github.com/KevinBusuttil/mercantis.core.flutter) | Metadata, local document/storage runtime, Flutter framework and eventual embedded Rust bridge | [Core guide](https://github.com/KevinBusuttil/mercantis.core.flutter/blob/main/docs/evolution/README.md) |
| Hub (this repository) | Application workflows, Solo/Team journeys, reporting, canonical plan and cross-repository acceptance evidence | This guide |
| [Team backend](https://github.com/KevinBusuttil/neuradix-atlas-team-backend) | Official Team commands, PostgreSQL, sync and reusable domain logic | [Backend guide](https://github.com/KevinBusuttil/neuradix-atlas-team-backend/blob/main/docs/evolution/README.md) |

Maintain the full architecture and plan here. Other repositories link to these canonical versions instead of maintaining independently edited copies. Their guides describe local responsibilities. Versioned implementation evidence must also record exact repository and dependency revisions.

## Start with P0

Use the Phase 0 prompt from this repository and inspect all three current repositories. Capture existing working features, known limitations, data/report invariants, configuration, customisations and offline behaviour. P0 may add baseline fixtures and small test utilities where necessary; it does not change application behaviour, run production migrations or start P1.

Track P0 outputs under `docs/evolution/phase-0/`. Do not mark the baseline complete merely because files exist: executed results, independent expectations and explicit unverified/device-required cases are needed.

## Relationship to existing plans

The [commercialisation plan](../COMMERCIALISATION_IMPLEMENTATION_PLAN.md) continues to govern M1–M4 release acceptance. P0–P7 are internal evolution phases and must not be confused with those milestones or older Phase 2/Phase 3 backend implementation labels. Work requested under this programme follows the evolution sequence, with the existing release gates retained.

Solo's ordinary operation must not require this backend, a cloud account or recurring internet access. Team's simple workflow remains available; collaboration does not force advanced ERP processes. Existing supported features, valuation methods, currencies and customisations stay in their editions. A technical upgrade must not silently recalculate posted history.

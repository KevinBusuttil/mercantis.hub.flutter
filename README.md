# mercantis.hub.flutter

**Current priority — 31 December 2026:** Team app/backend delivery first.
Follow the [Team delivery plan](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/team/TEAM_FIRST_DELIVERY_PLAN.md); Team RC/GA precede deferred
Solo release work. Preserve shared correctness and Solo's independent/offline,
non-finance-user requirements. This priority change does not complete any
release or device/pilot gate.

> **Application consolidation — 31 December 2026:** current product development
> moves to [Atlas Solo](https://github.com/KevinBusuttil/neuradix.atlas.solo.flutter)
> and [Atlas Team](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter).
> Each is one complete Flutter app with Core and Hub integrated in its source.
> Solo has a plain-language owner interface; Team has a fuller business/finance
> interface. See the [revised architecture and implementation plan](docs/evolution/README.md).
> This repository retains the legacy source and history. The information below
> describes that legacy application; use the new repositories for current builds.

Full ERP application shell built on [mercantis.core.flutter](https://github.com/kevinbusuttil/mercantis.core.flutter).

## Atlas architecture evolution

The [evolution guide](docs/evolution/README.md) contains the retained [architecture revision 0.9](docs/evolution/BTL_Rust_ERP_Architecture_v0_1.md), [M0/P0–P7 implementation plan revision 1.7](docs/evolution/Neuradix_Atlas_Evolution_Implementation_Plan.md) and [Claude Code Phase 0 prompt](docs/evolution/CLAUDE_CODE_PHASE_0.md).

For architecture-evolution work, start with **P0: preserve and establish the working baseline**. Preserve existing functionality, keep Flutter, and keep Solo simple, standalone and fully usable offline. Phase 0 does not implement the Rust migration. The commercial release gates below remain in force; evolution phases do not mark a release ready.

## Commercialisation roadmap

The canonical implementation sequence for taking Atlas to commercial readiness is:

- [`docs/COMMERCIALISATION_IMPLEMENTATION_PLAN.md`](docs/COMMERCIALISATION_IMPLEMENTATION_PLAN.md) — current four-milestone execution plan: Atlas Team RC → Atlas Team 1.0; Solo RC/1.0 deferred.
- [`docs/ROADMAP_V2_SOLO_TEAM.md`](docs/ROADMAP_V2_SOLO_TEAM.md) — strategic Solo/Team architecture and edition boundaries. Its older implementation-phase ordering is superseded by the commercialisation plan above.

For commercial-release work, implementation agents (Claude Code, ChatGPT/Codex, or maintainers) should read the commercialisation plan first, re-verify the stated gap against current `main`, and implement the earliest incomplete work package whose prerequisites are satisfied. For an explicitly requested architecture-evolution phase, follow the evolution plan and its phase boundary while retaining the applicable release gates.

## Platforms

Application id `com.neuradix.atlas` on every platform. Support levels are defined, with evidence, in [`docs/release/PLATFORM_MATRIX.md`](docs/release/PLATFORM_MATRIX.md). As of October 2026, **no platform is yet commercially supported**: each builds in CI, none has been tested on hardware.

| Platform | Min version | Release build in CI | Commercially supported |
|----------|-------------|---------------------|------------------------|
| Android phone / tablet | 7.0 (API 24) | Yes (unsigned; signed job behind the `release` environment) | Not yet (pilot target) |
| iOS / iPadOS | 17.0 | Yes (no codesign) | Not yet |
| macOS | 14.0 | Yes (ad-hoc signed) | Not yet |
| Windows | 11 (10 1809+ untested) | Yes (unsigned zip) | Not yet |

Release, signing and readiness: [`docs/release/`](docs/release/) — start with [`SOLO_RELEASE_READINESS.md`](docs/release/SOLO_RELEASE_READINESS.md). User guides: [`docs/solo/`](docs/solo/README.md).

## Modules

| Module | DocTypes |
|--------|----------|
| CRM | Lead, Opportunity, Contact, Customer |
| Selling | Quotation, Sales Order, Sales Invoice |
| Buying | Supplier, Purchase Order, Purchase Invoice |
| Stock | Item, Item Group, Warehouse, Stock Entry |
| Accounting | Account, Journal Entry, Payment |
| Setup | Company, Currency, Fiscal Year |

## Getting started

```bash
flutter pub get --enforce-lockfile
flutter run
```

## Architecture

Hub registers its DocTypes and workflows by calling `AppInstaller.install(HubManifest.build())`
during app boot. All document storage, sync, workflow, and expression evaluation is handled
by the `mercantis_core` package.

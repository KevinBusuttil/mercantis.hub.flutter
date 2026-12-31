# Core/Hub consolidation — M0

31 December 2026. This is implementation evidence for the repository consolidation,
not a claim that the full evolution or commercial release gates are complete.

## Source and repository layout

| Source | Imported revision | Destination in each edition |
| --- | --- | --- |
| `mercantis.hub.flutter` | `4b69b2160503dc106c8fa375c39184277f6481dd` | Application, ERP modules, workflows, tests, native runners and existing documentation |
| `mercantis.core.flutter` | `8c5645f7fd3ddaf0e194c57b3b2087b85945db43` | `lib/platform/core`, `lib/platform/core_ui`, `test/platform` |

Hub's pinned Core revision was `539c634635ca5c1772a1360878abdbeef7684498`.
Its package source matches the imported Core main revision exactly. The change
integrates that source; it does not upgrade the engine or replace the ledger rules.
See `tool/source_baseline.json`. The existing Team backend pin is retained.

Each edition has one `pubspec.yaml`, one package (`neuradix_atlas_app`) and one
normal `lib/main.dart` entry point. There is no Git dependency on the former Core
packages. Internal class, manifest, DocType, database and backup identifiers are
preserved. Their Mercantis/Hub names do not signify a separate deployed framework.
The legacy repositories retain the original sources and history.

## Implemented behaviour

| Area | Solo | Team |
| --- | --- | --- |
| Default experience | Owner view, plain business language | Business overview with financial and operational navigation; owner view remains available |
| Home | Today, invoicing, receipts/payments, expenses and accountant reports; stock action when enabled | Overview, sales, finance, financial reports, ledger in accountant view and approvals when connected |
| First setup | Local business setup, no Team invitation prerequisite | Prepare a company then connect it, or join an existing company by invitation |
| Financial authority | Existing local engine, usable offline | Existing server authority; missing session cannot enable local submit/cancel; configured offline POS contract retained |
| Accountant handover | Preselected reports behind a simple Prepare my reports action | Existing detailed reports and export options |
| Installation | `com.neuradix.atlas.solo` | `com.neuradix.atlas.team` |

Edition is fixed by `lib/edition/edition_defaults.dart` in its repository. It is
not a user-selectable financial-authority switch. View preferences affect
presentation, not server permissions. Both interfaces are retained in the common
source so paired fixes can be reviewed and ported without a new framework repo.

## Validation

Environment: Linux x86_64, Flutter 3.44.0, Dart 3.12.0. No production data was used.

| Check | Evidence at source import |
| --- | --- |
| Locked dependencies | `flutter pub get --offline --enforce-lockfile` passed in both edition checkouts |
| Static analysis | `flutter analyze --no-pub`: no issues |
| Edition and setup behaviour | 18 tests passed in the Team checkout, exercising both interfaces, local Solo posting, Team session/authority rules, offline POS and the year-end setup boundary |
| Shared runtime/contracts | 733 files match between editions with `tool/check_shared_sources.py`; only the declared edition default differs inside shared source |
| Native identity configuration | `tool/check_edition.py` passed for both editions, checking 11 files each; this is static configuration evidence, not a native build |
| Backend compatibility fixtures | All 16 accounting fixtures and the protocol JSON match backend pin `3cf978c79817a7bef9656e2a89565bcf322dc8fa` |
| Imported recovery/conflict tests | The 53 tests across the conflict, crash and backup/restore suites passed across focused runs after adapting child-process paths and the initial-write readiness signal. The affected 52-case run and the final one-case forced-crash run together cover the complete set |
| Full local suite | 1,521 passed, 20 skipped and 11 test-harness failures in the 22-minute run. All 11 failures belong to the three corrected suites covered by the focused reruns above; this was not one uninterrupted green local run |
| Published repository CI | See the hosted validation results below |

The initial runs identified test-harness adjustments: relocated subprocess paths,
a mutable recording buffer and a crash-test readiness signal that must follow
its first committed document. No integrity assertions were removed. The final
forced-crash case completed all six kill/reopen cycles successfully.

A Linux asset-bundle attempt could not finish because Flutter's native build
hooks require a configured Linux CMake cache. This application retains Android,
iOS, macOS and Windows runners; no native runner build or store/signing result
is claimed by that attempt.

<!-- FINAL_VALIDATION_RESULTS -->

The full Core and Hub Git histories are reachable from both new `main` branches.
The one-time import workflow and bundle chunks are absent from their current
trees. Published code checks run on the following consolidation commits; later
validation-note commits only change Markdown.

| Edition | Tested code commit | Hosted validation |
| --- | --- | --- |
| Solo | `eda8a77b760f92eaac7c7699044c71a7870227f3` | [Validate Atlas](https://github.com/KevinBusuttil/neuradix.atlas.solo.flutter/actions/runs/52948116542) — **passed: 1,532 tests, 20 skipped; analysis clean** |
| Team | `b71de344ebd6eddf80ab7dd605247ead74f13616` | [Validate Atlas](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/actions/runs/52948121844) — **passed: 1,532 tests, 20 skipped; analysis clean** |

Both hosted runs completed successfully on 31 December 2026. Each ran locked
dependency resolution, the 11-file edition identity check, static analysis and
the complete combined unit/widget suite selected by the normal CI command.
These are uninterrupted green runs of the published code, including the
corrected conflict and recovery tests. Live `team-e2e` cases are excluded from
this normal job and are not represented by these results.

Linux tests do not establish native installation, physical-device usability or
live Team server acceptance. Existing `team-e2e` tests require the pinned backend
and its database/environment; the manual full-acceptance workflow preserves them.

The combined validation exposed a pre-existing setup-checklist date boundary: the final fiscal day was compared with the current time of day. The checklist now compares calendar dates, with an explicit last-day/next-day regression test. Financial posting calculations are unchanged.

## Storage and deployment transition

The new bundle/package/product identities allow separate installation and data
directories. They do not automatically read or overwrite the legacy app's data.
For an existing Solo book, create a verified backup in the legacy app, retain
the original installation, restore into Solo and reconcile it before switching.
Do not copy a live SQLite database between applications.

For Team, reconnect/adopt the existing server company using the existing recovery
and device-registration flow. Do not seed a second company over an existing
remote book. A Solo-to-Team move with posted history must use the existing
explicit migration flow; the new Team shell does not authorise local posting.
Native signing, store records and entitlements for the new identifiers require
separate release configuration and validation. No store release or server
deployment is part of M0.

## Current delivery priority

On 31 December 2026, the product owner prioritised Team over Solo for the time
being. Follow the [Team delivery plan](../team/TEAM_FIRST_DELIVERY_PLAN.md):
refresh the consolidated Team/backend baseline, then close Team RC/GA gaps.
Dedicated Solo work is deferred; the requirements and test results recorded
here are preserved. The list below records retained obligations, not execution
order. The reprioritisation changes documentation, not the tested runtime.

## Retained work and honest limits

1. **P0.7, then P4.9:** observe non-finance business owners completing setup,
   an invoice, receiving money, recording a bill/expense, paying it, correcting
   a mistake and preparing their accountant's reports. They must succeed using
   the app's guidance without a finance person. Record assistance and confusing
   terms; automated UI tests cannot prove this requirement.
2. **P4.10:** complete accountant handover coverage. The current CSV export's date
   range filters the transaction list only; balance/profit summaries are current
   records. The interface states this explicitly. Period-qualified sales,
   purchase, tax, balance and attachment packages remain work to implement and
   reconcile; they are not claimed complete by the simpler export screen.
3. **P0.1–P0.6:** establish the complete preservation, accounting, stock, offline,
   compatibility and performance baseline. Imported tests plus M0 validation
   are evidence inputs, not completion of the full baseline catalogue.
4. Validate the new native identities, first-run/offline behaviour, backup restore
   and separate installation on each release platform. Obtain Team integration
   and representative device/pilot evidence before commercial release.
5. Continue P1–P7 in dependency order. Rust integration, new cost/closing models,
   visible stock adjustment history and other future financial capabilities
   remain governed by the revised plan. M0 does not implement those targets.

For every future shared fix, port it to the companion edition, link both commits
and run `python3 tool/check_shared_sources.py /path/to/companion`. The allowlist
covers financial/runtime/protocol source and shared architecture documents.
Edition defaults, native identities and edition-specific copy may differ.

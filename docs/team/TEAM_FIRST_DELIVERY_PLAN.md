# Atlas Team — current delivery priority

Decision: Kevin, 31 December 2026. **Prioritise Team over Solo for the time being.**
This changes the work queue and release order. It does not mark a feature,
security review, device test or commercial gate complete.

## Delivery order

| Priority | Work | Completion evidence |
| --- | --- | --- |
| 1 — now | Refresh the consolidated Team client/backend baseline and identify current M3 blockers | Exact app/backend revisions, pinned protocol/fixtures, supported command routes, reproducible integration results and a classified gap list |
| 2 | Finish Team RC work (M3), including usable company/member setup and operational/accountant workflows | Server authority, roles, numbering, concurrent stock/posting, sync, retry, restore and compatibility checks; real two-user/two-device acceptance |
| 3 | Finish Team commercial readiness (M4) | Qualified native packages, production backup/restore and monitoring, accepted service/recovery terms, supported migration route and real multi-user pilot with accountant reconciliation |
| Later — deferred | Resume Solo hardening/release (M1/M2) when reprioritised | Solo's own owner-usability, offline, recovery, accountant-handover and release evidence |

Milestone identifiers stay unchanged so existing links and evidence remain valid.
The active order is **M3 Team RC → M4 Team 1.0**, with **M1/M2 Solo deferred**.
Solo RC, Solo GA and Solo-specific user trials are not prerequisites for Team.
Do not treat the document order or milestone numbers as the execution order.

Team must still be approachable for business users while offering proper
financial terminology, reconciled reports and detailed tools for accountants
and CFOs. Prioritising Team does not mean making every operator use an
accountant's workspace.

## What runs now and what waits

The active repositories are `neuradix.atlas.team.flutter` and
`neuradix-atlas-team-backend`. Solo remains a maintained companion repository.
The shared architecture and plan remain identical in both apps; their existing
canonical-document location in Solo does not determine delivery priority.

- Refresh the Team-relevant P0 inventory, compatibility, accounting/stock and
  recovery evidence first. Reuse the M0 results and existing fixtures; do not
  repeat consolidation or reimplement features already verified.
- When evolution is needed for an actual Team blocker, follow its P1–P4
  dependencies, then the applicable Team P6/P7 upgrade, recovery and release
  gates. Existing Team commercial work can continue on the stable implementation;
  completing the entire Rust evolution is not a new release prerequisite.
- Defer Solo-only P0.7 observations, P4.9 owner-journey work, P4.10 Solo
  accountant-package work, P5 embedded-host adoption and P7.5 unaided Solo
  acceptance. P1.3 native embedding and Solo-only P2/P6 ports wait unless a
  selected shared change actually requires them. Record them as **deferred**,
  never complete. Team reports, exports and usability needed by its chosen scope
  remain Team obligations.
- Port changes to existing shared Flutter engine, financial, schema and protocol
  source to both repositories and run the shared-source comparison and relevant
  regressions. Team backend-only work and Team-only rollout need not wait for a
  new Solo interface or feature release. Retain the current local Solo path until
  a replacement is qualified; never introduce a mandatory Team service into it.
- Keep necessary correctness, security, compatibility and data-preservation fixes
  in Solo. Defer dedicated Solo feature expansion, polishing, pilot and release
  work. No existing Solo feature is removed or moved behind a Team subscription.

Solo's audience requirement is unchanged: business-minded people without finance
knowledge must eventually complete setup, ordinary work, corrections and report
preparation with the app's guidance, without a finance person's help. Its
standalone/offline contract and acceptance gates remain in force when that work
resumes. Team readiness cannot be inferred from Solo CI, and Solo readiness
cannot be inferred from Team acceptance.

## Next bounded increment

**Refresh the Team acceptance baseline on the consolidated app and its pinned
backend.** Use the [Phase 0 execution prompt](../evolution/CLAUDE_CODE_PHASE_0.md)
with Team as the coordinating repository. This is baseline/evidence work; it does
not authorise an unrelated runtime rewrite or production deployment.

1. Record current app/backend heads, the actual backend pin, protocol version and
   shared accounting fixtures. Inspect existing Team scope/authority and recovery
   evidence before declaring a gap. Historic October/November statuses are inputs
   to revalidate, not proof about the new executable.
2. Exercise the integrated Team client against the pinned backend with disposable
   synthetic data and the existing integration harness. Verify company/device
   onboarding, roles and revocation, supported sales/purchases/stock/payments,
   journal/expense/deposit paths, period locks, retry, concurrent posting and
   recovery. Keep the existing offline POS exception explicit.
3. Map operational and accountant/CFO entry points to real server commands and
   report sources. Record unsupported automated flows and required report/export
   gaps. Verify fresh-company setup; do not require a released Solo app first.
4. Check the supported take-on route for an existing business. The existing
   Solo-to-Team transfer may be a bounded technical dependency and must retain
   its reconciliation/recovery tests. It does not require Solo commercial launch
   or Solo UX completion. A direct Team historical/opening importer is **not
   assumed implemented**; record it as a Team blocker if the selected pilot needs
   it. Keep promised migration capability and its acceptance evidence in scope.
5. Produce `docs/evolution/phase-0/TEAM_ACCEPTANCE_BASELINE.md` with revision-linked
   results and `BLOCKER-TEAM-RC`, `BLOCKER-TEAM-GA`, `PILOT` or `POST-GA` findings.
   Link existing trackers instead of creating competing completion claims. Select
   the highest-priority unblocked Team gap as the next implementation increment.

Finish this increment with **Team baseline ready/incomplete**, full-program P0
status and the explicit deferred Solo list. Missing Team execution evidence
remains a Team blocker; missing Solo-only user observations do not block a
Team-scoped baseline. Do not mark the entire P0 programme complete on that basis.

## Release and validation rules

The [commercialisation plan](../COMMERCIALISATION_IMPLEMENTATION_PLAN.md) and
[Team scope/pilot tracker](TEAM_1_0_SCOPE_AND_PILOT.md) retain their actual release
gates. Native identity/signing checks, live-backend integration, real devices,
restores and pilot/accountant evidence are not replaced by the green M0 unit
suite. A Team release still needs the applicable shared correctness, accessibility,
onboarding, recovery and support requirements from M1/M2, qualified for Team;
only completion of the Solo edition itself is deferred.

Use [CI policy](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/CI_POLICY.md): documentation/link checks for documentation,
focused validation for bounded changes and the full relevant backend/contract
suite when authority, persistence or protocol changes require it. Do not start
unchanged native matrices or a Solo release campaign merely to maintain shared
source. This priority decision adds no deadlines or new release claims.

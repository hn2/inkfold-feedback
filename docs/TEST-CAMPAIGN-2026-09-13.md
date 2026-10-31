# Portfolio test campaign — 2026-09-13

## Current state
The portfolio contains multiple software families, protocol specifications, documentation, compiled trading runtimes, data directories, and duplicate Git worktrees. Several primary checkouts contain pre-existing uncommitted work. The user cannot identify staging accounts. Inventory records the starting commit, branch, dirty status, manifests and test files. Code changes, commits and deployment are outside this testing/reporting campaign.

## Intended approach
1. Identify canonical checkouts and nested applications; read repository instructions, test commands and fixtures.
2. Run existing deterministic unit, component, contract and integration suites with recorded commands, timestamps, exit codes and logs. Run independent projects with bounded concurrency; cap hanging commands and record incomplete execution.
3. Exercise novice, intermediate and expert workflows through CLI and web interfaces. Inspect desktop packaging/security contracts and, where supported, a separate test instance of the desktop UI.
4. Cover valid/invalid/empty/Unicode/large inputs, error recovery, state persistence, keyboard access, navigation, responsive layout and discoverability.
5. Exercise locally mocked multi-user boundaries: unauthenticated, owner, member, unrelated user, administrator; concurrent modifications, sharing revocation, role escalation, replay and idempotency.
6. Review security controls and run dependency advisories and targeted existing attack regressions. Distinguish proven defects from suspicious code, dependency advisories, and untested risks. Avoid reproducing secrets in evidence.
7. Produce per-project results, a prioritized defect register, reproducible procedures, coverage gaps and suggested fixes/improvements.

## Execution boundaries
Use local mocked services and disposable data for mutations. Do not place live trades, make payments, send email, alter production accounts, run deployment scripts or load-test public services. Public browsing, if used, is limited to ordinary read-only navigation. Missing staging/test identities remain a coverage gap, not a pass. Device/platform-specific checks require the corresponding runtime. Preserve pre-existing edits; record test-created changes separately. No feature implementation or release pipeline is requested.

## Scenario catalogue
| ID | Persona | Scenario | Expected result |
|---|---|---|---|
| N01 | Novice | First launch; help; discover main task | Clear next step and useful defaults |
| N02 | Novice | Empty/invalid input; unknown command | Actionable error; no mutation/crash |
| N03 | Novice | Sign-in, sign-out, expired session | Accessible controls; protected pages stay protected |
| N04 | Novice | Keyboard navigation and narrow screen | Visible focus, names, no blocked primary controls |
| I01 | Intermediate | Create/read/update/delete test object | Correct persistence and reversible cleanup |
| I02 | Intermediate | Search/filter/sort/paginate; empty results | Stable ordering and meaningful empty state |
| I03 | Intermediate | Import/export Unicode and malformed payloads | Round-trip fidelity; safe rejection |
| I04 | Intermediate | Offline/server failure; retry/restart | Useful error; no duplicate or lost operation |
| E01 | Expert | CLI automation, JSON output, exit codes | Scriptable output and consistent codes |
| E02 | Expert | Large inputs, boundaries, concurrent operations | Bounded resources; stable invariants |
| E03 | Expert | Configuration precedence and migration | Validation and compatible persisted state |
| M01 | Multi-user | User B requests User A object | Deny unauthorized access |
| M02 | Multi-user | Member attempts admin/billing action | Server rejects role escalation |
| M03 | Multi-user | Share then revoke; old token replay | Revocation respected; no stale access |
| M04 | Multi-user | Concurrent edits and webhook replay | Conflict handling; idempotent processing |
| S01 | Security | Injection/path traversal/unsafe URLs | Input constrained at trust boundary |
| S02 | Security | Session, token, OAuth, CSRF, CORS | Identity and origin validated |
| S03 | Security | Rate limits and oversized input | Correct bounded rejection |
| S04 | Security | Desktop IPC and preload capabilities | Sender authorization; least privilege |
| S05 | Security | Secrets and dependency advisories | No exposed secrets; actionable upgrade evidence |
| T01 | Trading | Risk, sizing, invalid prices, drawdown | Fail closed with mocked broker |
| T02 | Trading | Train/backtest/live contract parity | Consistent model and execution assumptions |

## Results
Project outcomes are recorded below. Unexecuted scenarios remain gaps, not passes.

## Project baseline
- Project: inkfold-feedback
- Commit: b28edfb
- Branch: master
- Existing dirty paths: 0

## Final project results

Inventory/manifest review only. No suitable isolated executable suite was run. This is not a functionality pass.

Final state: documentation only; product fixes are recommendations. Remaining staging, platform, long-running and source/binary-parity coverage gaps are documented in the consolidated report. No product deployment or unrelated change is included in the campaign publication.

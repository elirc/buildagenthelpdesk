# Verification record

The staged regression was executed from the project root with:

```text
node --experimental-vm-modules --test tests/runtime-ticket-update.test.mjs
```

The result was four passing Node tests and zero failures. The first test loads the real `updateTicketAction`, supplies a nonempty ticket fixture, makes `update` return a `P2025` conflict, and verifies the stale error plus zero audit and notification writes. The second test makes the same production action receive a committed update and verifies one audit write, zero notifications for unchanged status, the returned DTO fields, and the organization and timestamp predicate. The third verifies an inaccessible ticket stops before persistence; the fourth verifies an unrelated persistence error is rethrown unchanged with no side effects. The local helper is [`tests/helpers/load-typescript.mjs`](../tests/helpers/load-typescript.mjs); it is delivered inside the staged project so the command does not depend on a repository-relative helper outside the project.

The source comparison baseline is [`snapshots/apps-web-lib-actions.ts.before`](snapshots/apps-web-lib-actions.ts.before). The changed production file is [`apps/web/lib/actions.ts`](../apps/web/lib/actions.ts). The test executes actual production code through a VM loader and explicit module contracts. The database, Next runtime, full Vitest suite, live connector, and full typecheck are not exercised by this check. In particular, the mocked repository cannot prove transaction isolation or timestamp precision on the deployed database. A follow-up integration test should perform two real edits and inspect the persisted audit rows.

The evidence is intentionally narrower than a claim of complete lost-update prevention: this patch covers the `updateTicketAction` write boundary. Reviewers should inspect the original snapshot, read the `update` predicate, and confirm that every audit or notification branch follows the known-P2025 guard. The course links the source, test, helper, and snapshot so the lesson remains reproducible after staging.

## Astra execution evidence

The captured focused production-source suite executed 4 tests: all passed, zero failed and zero skipped. Read the [captured output](evidence/crud-b02-astra-runtime.log) and [exact command and limits](evidence/results.json). Earlier check records remain preserved in the workspace.

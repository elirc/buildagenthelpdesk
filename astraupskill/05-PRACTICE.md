# Practice: predict before you run

Use [`apps/web/lib/actions.ts`](../apps/web/lib/actions.ts), the original [`snapshots/apps-web-lib-actions.ts.before`](snapshots/apps-web-lib-actions.ts.before), and [`tests/runtime-ticket-update.test.mjs`](../tests/runtime-ticket-update.test.mjs). Record answers before opening the solutions chapter.

**Exercise 1 — predicate reading (2 points).** List the three values that must match for the staged `update` to affect a row. Explain which one expresses authorization and which one expresses freshness.

**Exercise 2 — side-effect ordering (3 points).** The repository throws a Prisma-style `P2025`. Predict the values of `auditWrites` and `notifications` in the supplied test. Then identify the line of reasoning that would make either value incorrect if the guard were placed after the audit call.

**Exercise 3 — successful edit (3 points).** The first read returns title `Old`, `updatedAt=19:00`; `update` returns the committed row with title `New`. Predict whether the action resolves or rejects, and how many audit and notification writes occur when status is unchanged.

**Exercise 4 — review design (4 points).** Propose one integration test against a real test database that distinguishes timestamp equality from timestamp precision loss. State the inserted row, the two update attempts, and the assertion that demonstrates stale rejection.

**Exercise 5 — boundary analysis (3 points).** Name one race this patch catches and one race it does not claim to catch. Your answer must reference a different action or a transaction boundary rather than saying only “another race.”

**Exercise 6 — implementation task (5 points).** Sketch a review comment for a future contributor who wants to replace the current object returned by `update` with a separate post-write `findFirst` query. Include the DTO, audit, and notification questions they must answer before changing it.

Award the stated exercise points for exact predicates, correctly ordered effects, reproducible integration steps and limitations grounded in named code paths. The six exercises total twenty points. Fifteen points indicates you can review this change independently; ten to fourteen merits a paired review; below ten, repeat the worked trace.

# Solutions and review rubric

**Exercise 1 solution.** The identity `id`, organization owner `organizationId`, and freshness marker `updatedAt` must match. The organization is the data boundary; the timestamp is the edit-version precondition. Identity alone is insufficient because it permits an unconditional last writer.

**Exercise 2 solution.** Both counters remain zero. The action throws its reload error immediately inside the `P2025` catch, before `writeAuditEvent` or notification fan-out. A test that uses an empty list of writes would be weak; this fixture has actual counters and a nonempty ticket.

**Exercise 3 solution.** The action resolves after revalidation. It writes one audit event for the accepted edit and zero notifications because status remains `NEW` and assignment is unchanged. The runtime test verifies exactly that behavior against the real action.

**Exercise 4 solution.** Insert one ticket with a known high precision timestamp, pause request A immediately after its server-side `findFirst`, update the ticket through request B so its timestamp changes, then resume A at its conditional update. Assert the action raises the stale error, the row retains B's values, and the audit table has no A event. Run the same test on the deployed database connector to expose truncation or rounding.

**Exercise 5 solution.** The patch rejects request A when another writer changes the timestamp after A's server-side read and before its update. It does not protect a browser form whose stale values arrive before the action reads a newer timestamp, or writes that retain an identical timestamp. It does not claim to protect an unrelated action that still calls unconditional `ticket.update`, nor does it turn the complete read, write, and audit sequence into one serializable transaction.

**Exercise 6 solution.** Ask whether the returned object preserves the action's expected status, assignment, title, and SLA fields; whether the audit's `after` values still describe the committed row; and whether notification decisions use committed state. The current update DTO is the committed result. A separate reread could observe another writer's fields or a deletion, so retaining the update result keeps audit and notification decisions tied to this accepted mutation.

Review the staged source against [`snapshots/apps-web-lib-actions.ts.before`](snapshots/apps-web-lib-actions.ts.before). Approve when the CAS predicate is visible, the P2025 guard precedes every side effect, the update returns the committed DTO, and the runtime test proves the P2025 and committed-row branches. Request changes if the test only mocks a copied function, claims live database coverage, or removes the ownership predicate.

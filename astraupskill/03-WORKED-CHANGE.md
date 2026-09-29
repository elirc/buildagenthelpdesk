# Worked change: make a ticket edit conditional

The baseline is preserved in [`snapshots/apps-web-lib-actions.ts.before`](snapshots/apps-web-lib-actions.ts.before). In that file, the action has already read `before`, but its write is an unconditional `prisma.ticket.update({ where: { id: ticketId }, data })`. That is the defect: the read establishes an edit context, while the write ignores it. The audit call later in the function cannot repair a lost update because it records what the action believed it changed.

The staged change keeps the data object and the surrounding authorization intact, replacing only the persistence boundary:

```ts
let after;
try {
  after = await prisma.ticket.update({
    where: { id: ticketId, organizationId: user.organizationId, updatedAt: before.updatedAt },
    data: updateData,
  });
} catch (error) {
  if (error && typeof error === "object" && "code" in error && error.code === "P2025") {
    throw new ActionError("This ticket changed before your edit was saved. Reload and try again.");
  }
  throw error;
}
```

The update itself returns the accepted row, including its status and assignment. Keeping that DTO avoids a second read that could observe a subsequent writer or a deletion after our commit. The test at [`tests/runtime-ticket-update.test.mjs`](../tests/runtime-ticket-update.test.mjs) supplies a nonempty ticket fixture, checks the organization predicate, and returns a `P2025` conflict for the stale case. It then returns a committed update and verifies exactly one audit write and no notification for an unchanged status.

A reviewer should inspect the original snapshot, the changed predicate, and the side-effect ordering together. If the error were thrown after `writeAuditEvent`, the user would see a conflict while the audit trail claimed success. If the organization predicate were omitted, freshness would be checked without ownership. The implementation is deliberately bounded: it does not refactor every ticket action.

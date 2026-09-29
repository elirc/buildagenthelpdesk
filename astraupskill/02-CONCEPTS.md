# Compare-and-set for CRUD edits

A normal CRUD update often looks like `update({ where: { id }, data })`. That statement identifies a row, but it does not state which version the editor saw. If two server actions overlap between reading and writing, an unconditional update can overwrite a change that occurred after its read. A compare-and-set write adds a precondition: update the row only when its identity, ownership boundary, and version still match. In this project the version is the existing `updatedAt` value.

The staged predicate is conceptually:

```ts
await prisma.ticket.update({
  where: { id: ticketId, organizationId: user.organizationId,
           updatedAt: before.updatedAt },
  data: updateData,
});
```

The update either returns the committed row or raises Prisma error code `P2025` when the extended unique predicate matches no row. The action maps that known conflict to a reload error before writing an audit or notification. Other database errors are rethrown, so operational failures are not mislabeled as user conflicts.

This guard is narrower than a universal concurrency solution. It does not protect unrelated actions that still use unconditional updates, and it does not prove serializable behavior for a sequence of separate reads and writes. It also relies on the database storing and comparing the timestamp at the precision used by the client. A production integration test should verify that the deployed Prisma connector preserves that equality. A stale browser form is not protected across its whole editing session because the form does not submit its originally observed version. Two writes sharing the same timestamp can also evade this check; a dedicated increasing version would give a different contract. The authorization check remains necessary because a matching timestamp must never grant cross-organization access.

The runtime fixture in [`tests/runtime-ticket-update.test.mjs`](../tests/runtime-ticket-update.test.mjs) models both outcomes and asserts audit counts. It is intentionally not a live database claim. Reviewers should ask three questions: what exact value did this server request read, what exact predicate was written, and which side effects happen only after a successful update? Those questions generalize to inventory reservations, document publishing, and ownership transfers.

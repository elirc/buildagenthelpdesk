# Codebase map and request path

Start at [`apps/web/lib/actions.ts`](../apps/web/lib/actions.ts), where `updateTicketAction(formData)` is a server action. It obtains the actor through `requireActionUser`, parses the form, and reads a ticket with an organization predicate. `assertCanAccessRecord` from [`apps/web/lib/access.ts`](../apps/web/lib/access.ts) rejects a missing or inaccessible record before mutable work. The action then computes the update data, persists it with an extended unique predicate, receives the committed row, and calls `writeAuditEvent` from [`apps/web/lib/audit.ts`](../apps/web/lib/audit.ts). Status or assignment changes can call notification fan-out, and the end revalidates the ticket and list paths.

The bounded change is in the persistence seam. The before version used one `ticket.update` identified only by `id`. The staged version keeps `ticket.update`, but adds `{id, organizationId, updatedAt: before.updatedAt}` to its extended unique predicate. This is a compare-and-set: the database accepts the edit only if the row still has the version observed by this request. The returned update DTO is the committed row used by the existing audit and notification paths, so there is no second read that could observe a later writer.

Trace the runtime test at [`tests/runtime-ticket-update.test.mjs`](../tests/runtime-ticket-update.test.mjs). It loads the real action through [`tests/helpers/load-typescript.mjs`](../tests/helpers/load-typescript.mjs), while supplying narrow stubs for Next and the database. The fake repository records the extended unique predicate and either throws a Prisma-style `P2025` or returns the committed row. That means the test exercises production branching, not a copied function. The original source snapshot is useful when reviewing why the conditional predicate and known P2025 mapping were introduced.

| Layer | Responsibility | Evidence |
| --- | --- | --- |
| action | parse, authorize, mutate, side effects | `actions.ts` |
| access | organization record checks | `access.ts` |
| repository contract | conditional update or P2025 | runtime fake |
| audit | durable explanation of accepted change | `audit.ts` |
| verification | stale and successful paths | runtime test |

When navigating the code, keep ownership and freshness separate: the former answers “may this actor touch this row?”, while the latter answers “does this row still have the timestamp this server request read?” Both must be true.

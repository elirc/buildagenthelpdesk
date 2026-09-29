# Testing and debugging the state boundary

Run the portable regression from the staged project directory:

```text
node --experimental-vm-modules --test tests/runtime-ticket-update.test.mjs
```

The loader imports the real `apps/web/lib/actions.ts` and strips TypeScript syntax in a VM. Stubs implement only the module contracts needed to reach `updateTicketAction`: cookies identify an active user, Prisma exposes user and ticket methods, and audit/notification repositories count writes. This arrangement is valuable when the full workspace install is unavailable because it observes production control flow without copying the action into the test.

Debug in this order. First, confirm the initial `findFirst` returns a ticket with a real timestamp and organization. Second, inspect the `update` arguments; the test should see `id`, `organizationId`, and the exact `updatedAt`. Third, force a `P2025` and verify the thrown message occurs before the fake audit counter increments. Fourth, return the committed `after` object, then check audit and notification counts. A common false positive is an empty fixture: a branch may pass while no meaningful data is actually sent. Another is expecting a redirect when the action ends with path revalidation and returns normally.

| Symptom | Likely cause | Next check |
| --- | --- | --- |
| a `P2025` conflict but audit is one | side effect moved before guard | inspect action order |
| predicate lacks organization | ownership scope lost in rewrite | assert `args.where` |
| success test expects rejection | action returns after revalidation | inspect function tail |
| timestamp mismatch | serialization or precision issue | compare epoch values |

The portable test does not validate a live Prisma connector, transaction isolation, or the full capability matrix. Those are follow-up integration checks. Its claim is precise: four focused cases of the real action execute with deterministic repository contracts: stale rejection, accepted update, inaccessible ticket and unrelated persistence failure. Domain transition and SLA helpers are substituted, so their rules are not validated here.

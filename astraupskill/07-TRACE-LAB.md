# Trace lab: follow one request to its writes

Use the runtime fixture in [`tests/runtime-ticket-update.test.mjs`](../tests/runtime-ticket-update.test.mjs) and the action in [`apps/web/lib/actions.ts`](../apps/web/lib/actions.ts). Draw the request twice: once with `updateCount=0`, once with `updateCount=1`.

| Step | Count zero path | Count one path | Observable evidence |
| --- | --- | --- | --- |
| cookies | user id `u1` | user id `u1` | auth stub |
| user read | org `org1`, agent role | org `org1`, agent role | fake user |
| ticket read | `t1`, timestamp 19:00 | same | `before` fixture |
| access check | passes | passes | real access module |
| conditional write | throws `P2025` | returns committed row | fake `update` |
| conflict guard | throws reload error | continues | action branch |
| audit | zero writes | one write | `auditWrites` |
| notification | zero | zero, unchanged status | `notifications` |
| revalidation | unreachable | detail and list paths revalidate | no redirect |

Now alter the lab mentally. If the organization in `before` is `org2`, the initial access check should reject before `update`; this is an authorization boundary, not a stale conflict. Because `update` returns the committed row, there is no post-write reread branch. If the status changes to `ESCALATED`, the accepted path performs the status notification and an escalation audit according to the existing production branches. Those branches belong to the old action contract; the CAS patch only decides whether the mutation is accepted.

For each trace, distinguish mutation, error outcome and follow-up side effects. In the stale path the conditional update matches no row and the action throws `ActionError`; audit and notifications are not reached. In the accepted path the update succeeds first, then the audit uses the returned row. There is no post-write read. This ordering is the key invariant. A trace that says “database update happened, then conflict error” is internally inconsistent because `P2025` means no row matched the extended predicate. Repeat the trace with a real test database later to validate connector timestamp semantics.

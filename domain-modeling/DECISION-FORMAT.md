# Decision Format

Decisions are dated lines in the `Decisions` section of the project's Notion card, oldest first:

```md
- 2026-12-16: Google sign-in, not user names and passwords, so nobody has a password to forget.
```

That's it. The value is in recording *that* a decision was made and *why*, not in filling out sections. One line is usually enough.

Add a sentence only when it earns its place:

- **What was turned down**, when someone is likely to suggest it again
- **What follows from it**, when the effect is not obvious

When a decision changes, add a new line that says what it replaces, and add "Replaced on {date}" to the old one. Do not delete it.

## When to record one

A decision the user made that outlives the current piece of work is always worth a line. For anything else, all three of these must be true:

1. **Hard to reverse**: the cost of changing your mind later is meaningful
2. **Surprising without context**: a future reader will look at the code and wonder "why on earth did they do it this way?"
3. **The result of a real trade-off**: there were genuine alternatives and you picked one for specific reasons

If a decision is easy to reverse, skip it: you'll just reverse it. If it's not surprising, nobody will wonder why. If there was no real alternative, there's nothing to record beyond "we did the obvious thing."

### What qualifies

- **Architectural shape.** "We're using a monorepo." "The write model is event-sourced, the read model is projected into Postgres."
- **Integration patterns between contexts.** "Ordering and Billing communicate via domain events, not synchronous HTTP."
- **Technology choices that carry lock-in.** Database, message bus, auth provider, deployment target. Not every library: just the ones that would take a quarter to swap out.
- **Boundary and scope decisions.** "Customer data is owned by the Customer context; other contexts reference it by ID only." The explicit no-s are as valuable as the yes-s.
- **Deliberate deviations from the obvious path.** "We're using manual SQL instead of an ORM because X." Anything where a reasonable reader would assume the opposite. These stop the next engineer from "fixing" something that was deliberate.
- **Constraints not visible in the code.** "We can't use AWS because of compliance requirements." "Response times must be under 200ms because of the partner API contract."
- **Rejected alternatives when the rejection is non-obvious.** If you considered GraphQL and picked REST for subtle reasons, record it; otherwise someone will suggest GraphQL again in six months.

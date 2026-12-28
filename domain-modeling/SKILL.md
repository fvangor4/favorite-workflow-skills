---
name: domain-modeling
description: Build and sharpen a project's domain model. Use when discussing codebase terminology, writing or editing a project's glossary, or recording or editing a lasting design decision. Both are kept on the project's Notion card, never in the project.
---

# Domain Modeling

Actively build and sharpen the project's domain model as you design. This is the *active* discipline: challenging terms, inventing edge-case scenarios, and writing the glossary and decisions down the moment they crystallise. (Merely *reading* the glossary for vocabulary is not this skill: that's a one-line habit any skill can do. This skill is for when you're changing the model, not just consuming it.)

## Where it is kept

On the project's Notion card, never in a file in the project:

- **Glossary**: the terms, in the format of [GLOSSARY-FORMAT.md](./GLOSSARY-FORMAT.md)
- **Decisions**: the lasting choices, in the format of [DECISION-FORMAT.md](./DECISION-FORMAT.md)

Read `../dev-workflow/references/notion.md` (relative to this skill's directory) for how to find the card, edit it safely, and what to do when Notion cannot be reached. If that file is missing, stop and tell the user to install `dev-workflow` from https://github.com/fvangor4/favorite-workflow-skills.

Add a section only when you have something to write: Glossary when the first term is resolved, Decisions when the first decision is made.

Some projects have a `CONTEXT.md`, a `CONTEXT-MAP.md` or a `docs/adr/` folder from before this. Read them as background. Do not add to them, move them or delete them. When you change a term that is defined there, write the new definition on the card and tell the user the old file is out of date.

## During the session

### Challenge against the glossary

When the user uses a term that conflicts with the existing language in the glossary, call it out immediately. "Your glossary defines 'cancellation' as X, but you seem to mean Y. Which is it?"

### Sharpen fuzzy language

When the user uses vague or overloaded terms, propose a precise canonical term. "You're saying 'account': do you mean the Customer or the User? Those are different things."

### Discuss concrete scenarios

When domain relationships are being discussed, stress-test them with specific scenarios. Invent scenarios that probe edge cases and force the user to be precise about the boundaries between concepts.

### Cross-reference with code

When the user states how something works, check whether the code agrees. If you find a contradiction, surface it: "Your code cancels entire Orders, but you just said partial cancellation is possible. Which is right?"

### Update the glossary as you go

When a term is resolved, update the card's Glossary right there. Don't batch these up: capture them as they happen.

The glossary should be totally devoid of implementation details. Do not treat it as a spec, a scratch pad, or a place for implementation decisions. It is a glossary and nothing else.

### Record decisions sparingly

Record a decision without asking when the user made it in this conversation and it outlives the current piece of work. The smaller answers that shape one plan belong on that plan. Offer to record one of your own only when all three are true:

1. **Hard to reverse**: the cost of changing your mind later is meaningful
2. **Surprising without context**: a future reader will wonder "why did they do it this way?"
3. **The result of a real trade-off**: there were genuine alternatives and you picked one for specific reasons

If any of the three is missing, skip it.

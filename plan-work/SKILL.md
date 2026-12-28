---
name: plan-work
description: Creates and develops the plan for a code change as a page inside the project's Notion card — intent, open questions, unknowns, rigor contract, and task breakdown — and stops for the user's approval. Dispatched by dev-workflow when there is no plan for the work or when it is still a draft. Use directly when the user asks to plan, spec, scope, or think through a change before building it, or when resuming an unfinished plan.
---

# Plan Work

Produces a plan page in Notion that the user approves. Writing implementation code during this skill is forbidden, and so is saving the plan in the project.

Before you start, read these (paths are relative to this skill's directory):

- `../dev-workflow/references/notion.md` for finding the card and writing to it
- `../dev-workflow/references/plan-page.md` for the page structure
- `../dev-workflow/references/contract.md` for the contract

**Requires:** `dev-workflow` installed in the same skills folder as this skill (its `references/` files are read directly), plus the `codebase-recon` skill. If either is missing, stop and tell the user to install the whole dev-workflow group from https://github.com/fvangor4/favorite-workflow-skills. Do not improvise the missing pieces.

## Step 1: Create the page immediately

Before the intent is settled, before there are tasks. Create it inside the project's card, titled `Draft: <name>`, with the top lines and a one-line problem statement. Name it for what will change for the people who use it.

This is not bookkeeping. It means the conversation survives a dropped session — a later session reads the page, sees `Draft:`, and resumes where it stopped. Add to the page as answers arrive rather than holding the discussion in context.

If Notion cannot be reached, follow "When Notion cannot be reached" in `notion.md`. Never fall back to a file in the project.

## Step 2: Pin down the intent

Ask only what you cannot find out yourself, and **ask until the intent is genuinely clear**. Every ambiguity resolved here is rework avoided later.

How to ask:

- A few questions at a time, the ones that change the plan most first.
- Plain, short words. Describe what the user would see, not how the code works.
- Give your suggested answer with each question, so "yes to all" is enough.
- Decide small technical matters yourself and say what you chose.

Work through these. Most are yours to think about; ask only where the answer is really the user's:

- **Boundaries.** What happens at the edges — empty input, two people at once, a failure halfway, the second time it runs?
- **Non-goals.** What must explicitly *not* change?
- **Observability of done.** How would the user know this worked? What would they check? If nobody can name a check, the requirement isn't pinned yet.
- **Failure in real use.** When this goes wrong, what does it look like, and who notices?
- **Existing behavior.** What happens today — is it wrong, or just undefined?

Write the answers into **Intent** as you get them. Anything the user defers goes into **Open questions** and blocks approval. A decision that outlives this piece of work also goes on the card, under **Decisions**.

`Done when` criteria must be observable. Rewrite vague answers into checkable ones before recording them.

## Step 3: Set the contract

Run the escalation checklist in `../dev-workflow/references/contract.md` against the change. Record what fired on the Triggers fired line, and write the resulting Contract line.

You are pattern-matching against named categories, not estimating risk. If a category applies, it fires — even if the change feels small.

## Step 4: Resolve unknowns

List everything about the codebase you'd otherwise discover mid-implementation: where something lives, whether a mechanism already exists, what a caller expects, how something is configured.

Dispatch one `codebase-recon` subagent **per unknown, in parallel**. Write each answer back into **Unknowns** with its `file:line` citation.

Do not explore the codebase yourself. Recon exists so that tens of thousands of tokens of searching stay out of this context.

## Step 5: Break into tasks

- **One behavior per task.** If a task's description needs "and", it is probably two tasks.
- **Roughly ≤3 files each.**
- **Ordered so every task leaves the build green.** A task that leaves the repo uncompilable is scoped wrong.
- **Each names its files.** The implementer may touch only these.
- **Add a contract line only where it differs** from the plan's. Most tasks won't have one.

All the tasks of a plan land in one pull request. If that would be too much to look over at once, propose splitting it into separate plans.

Tasks must be independently resumable — the plan page plus the named files should be enough to implement a task from a cold context. If a task only makes sense in the shadow of the previous task's working memory, merge them or restate the dependency in the task line.

## Step 6: Stop

Show the user, in the chat, in plain words:

- what will change for them, and what will not
- the tasks, one short line each
- how it will be checked
- a link to the plan page

Say that approving it means you will build it on a branch and open one pull request, and that nothing is merged or deployed without them. Then ask for the go-ahead and stop.

**Do not approve it yourself.** A plain yes in the chat is approval; the user does not have to open Notion. When they give it, update the title, the Approval line and the card's Progress, as `notion.md` describes.

If they ask for changes, make them on the page and ask again. If Open questions remain unanswered, say so and do not present the plan as ready.

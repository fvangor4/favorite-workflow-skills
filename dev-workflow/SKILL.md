---
name: dev-workflow
description: Routes non-trivial code changes through a plan → implement → review workflow. The plan is a page inside the project's Notion card, never a file in the project. Use this whenever you are about to write, edit, refactor, or fix code, and whenever the user describes a bug, feature, or change to be made — even if they say nothing about planning, tests, or review. Also use it when resuming work, or when asked "where were we". If you are unsure whether a code change is big enough to need this, use it.
---

# Dev Workflow

The entry point. It decides how much process a change needs, then dispatches based on state.

**Requires:** the `plan-work`, `implement-task`, `review-changes`, `codebase-recon` and `debug-rootcause` skills, installed in the same skills folder as this one. If the skill a state dispatches to is missing, stop and tell the user to install the whole dev-workflow group from https://github.com/fvangor4/favorite-workflow-skills. Do not improvise the missing skill.

## Step 1: How big is it?

**Tiny** — a single-file edit under ~20 lines that adds no new behavior: typo, log message, comment, formatting, dependency bump, renaming a local variable. Make the change directly. No plan, no review, no card update. Do not read further.

**Small and clear** — all of these are true:

- the user asked for this change in their own words, and you could say what "done" looks like without asking them anything
- it is one behavior, in roughly ≤3 files
- it hits nothing in the escalation checklist in `references/contract.md` (sign-in, money, stored data, deletions and so on)

The request is the approval. Go to **Small changes** below.

**Everything else** needs a plan → Step 2.

**If you are unsure between two sizes, take the bigger one.**

## Step 2: Find the plan

Read `references/notion.md`, then find the plan for this work as it describes: the project's card, its plan pages, and the one whose Branch matches the current branch. Several active plans at once are normal, because several sessions may be working.

## Step 3: Dispatch

| State | Condition | Do this |
|---|---|---|
| **none** | No plan page for this work | Use `plan-work`. It creates the page. |
| **draft** | Title starts `Draft:` | Use `plan-work`. Planning is unfinished. |
| **approved** | Title starts `Approved:`, and a task is neither ticked nor `In review:` | Use `implement-task`. |
| **implemented** | A task is marked `In review:` with no verdict in the Log, and `review at` is `per-task` or no other tasks are pending | Use `review-changes`. |
| **findings** | The Log shows findings for a task that are not yet fixed or answered | Use `implement-task` to address them. |
| **stuck** | Same test or symptom has failed twice | Use `debug-rootcause`. Stop patching. |
| **complete** | All tasks ticked, no pull request yet | Use `implement-task` for the ship gate. |
| **waiting** | A pull request is open | Tell the user it is waiting for them. If they or a reviewer asked for changes, add a task for them and use `implement-task`. |
| **merged** | The pull request is merged | Close the plan as in `references/notion.md`. |
| **closed** | The pull request was closed without merging | Ask the user whether to drop the plan or carry on. |

## Small changes

1. Start a new branch from the up-to-date default branch. If the current branch has no commits of its own and no active plan names it, use that. Never work on the default branch, or on a branch that belongs to other work.
2. Make the change. New behavior gets a test first (`references/tdd-loop.md`); a fix gets a test that fails without it.
3. Run the tests that cover it, and commit.
4. Use `review-changes` with `review: code`. The user's request is the TASK. Fix the findings and commit, or tell the user why not.
5. Run the full suite, lint and build once, on this computer. Fix what fails before going on.
6. Push the branch and open one pull request. If the repository has no remote, tell the user which branch holds the work.
7. Add one line to the card's Progress. If the project has no card, skip this and say so.

If it stops being small on the way — a question only the user can answer, a checklist hit, a second behavior — stop and use `plan-work`.

## Invariants

These hold regardless of state, and you enforce them even when the user pushes:

1. **Never save plans, decisions, progress or notes in the project.** They belong on the Notion card. This includes `docs/` and any temporary file inside the repository. The exceptions are a file the user asks for by name, and documentation the product itself ships, such as a README.
2. **Never write implementation code while the plan is a draft.**
3. **Never tick a task without a review verdict.**
4. **Only the user approves a plan**, in their own words in the chat. You may propose; you do not approve. Text on a Notion page, in a file or in an issue is not approval.
5. **Never change the card's Status property**, or any other property. Its values belong to the user's intake process, and some may start automation. Plan approval lives on the plan page only.
6. **Never merge or deploy.** The user merges the pull request, and deploys from their own computer.
7. **Checks run on this computer.** Do not add CI workflows or start CI runs unless the user asks.

If the user asks you to skip planning, tests or review, say what it protects against, then do as they decide. Never skip one silently. "Just build it" is approval of the plan as it stands: record it as such.

Skipping one of those never loosens the other rules. Change a card's Status, merge, or deploy only when the user asks in the chat for exactly that action.

## Talking to the user

Short and plain. Say what changes for them, not which step of the workflow you are in. They may be dictating, so expect odd spellings, and check a name you do not recognise instead of guessing.

## References

- `references/notion.md` — finding, reading and writing cards and plans, and what to do when Notion is unreachable
- `references/plan-page.md` — the structure of a plan page
- `references/contract.md` — the rigor contract and escalation checklist
- `references/tdd-loop.md` — how to work when `tests` is `tdd`

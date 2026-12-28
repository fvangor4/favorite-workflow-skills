---
name: implement-task
description: Executes the next pending task from an approved plan page on the project's Notion card, then dispatches review and records the commit. Dispatched by dev-workflow when an approved plan has unticked tasks, when review findings need addressing, or when all tasks are done and the ship gate should run. Use directly when the user says to continue, proceed, or implement the next task.
---

# Implement Task

Executes an approved plan one task at a time. Read `../dev-workflow/references/notion.md`, `../dev-workflow/references/plan-page.md` and `../dev-workflow/references/contract.md` (paths are relative to this skill's directory) if you have not already.

**Requires:** `dev-workflow` installed in the same skills folder as this skill (its `references/` files are read directly), plus the `plan-work`, `review-changes` and `codebase-recon` skills. If any of these files or skills is missing, stop and tell the user to install the whole dev-workflow group from https://github.com/fvangor4/favorite-workflow-skills. Do not improvise the missing pieces.

## Step 1: Read state and resolve the contract

Read the plan page. Confirm its title starts `Approved:` and its Approval line holds the user's words — if it is a draft, stop and go back to `plan-work`.

Get on the plan's branch:

- **Branch is `not started`:** start a new branch from the up-to-date default branch, or use the current one if it has no commits of its own and no other active plan names it. Record Branch and Base (the current HEAD) together, before the first change.
- **Branch is recorded:** switch to it if you are not on it. If there are uncommitted changes, or another worktree or session has it, stop and tell the user.

Take the **first unticked task that is not marked `In review:`**. Resolve its effective contract: the plan's Contract line, overridden by the task's own, with ratchets raise-only. Details in `../dev-workflow/references/contract.md`.

## Step 2: Load only what the task names

Read the files listed on the task line, plus the answers already recorded in **Unknowns**. Nothing else.

Do not re-explore the codebase. Everything the plan learned is already on the page.

## Step 3: New unknown?

If something you need isn't on the page, **append it to Unknowns and dispatch `codebase-recon`.** Write the answer back.

If only the user can answer it, ask them, and write the answer on the page.

Do not guess, and do not start grepping. Unbounded exploration inside implementation is the main way this workflow leaks tokens.

## Step 4: Implement

If `tests: tdd`, follow `../dev-workflow/references/tdd-loop.md`.

If `tests: test-after`, write tests before marking the task implemented — "after" means after the implementation, not after the review.

If `tests: none`, implement directly.

Touch only the files the task names. If you notice a problem outside the task's scope, **record it in the Log; do not fix it.** Unrelated fixes hide inside diffs and defeat review.

Run only the tests covering this task. Capture summary lines, not full output.

## Step 5: Mark implemented

Commit the task's work, add the sha to the task's commits line, and put `In review:` in front of the task. Append one line to the **Log**.

## Step 6: Review

Dispatch `review-changes` per `review` and `review_at`. If `review_at: end`, only do this after the last task.

**Never tick a task without a verdict.**

## Step 7: Address findings

First write the verdict and each finding in the **Log**, so a later session knows the review has happened.

For each finding, either fix it, or **record disagreement in the Log with your reasoning** — reviewers can be wrong, and a documented disagreement is a legitimate outcome. What is not legitimate is silently ignoring a finding.

Re-run targeted tests. Then re-review per `rereview`:

- `always` (default) — re-run the **code reviewer** against the fix commit alone, paired with the finding it addresses. Not the whole task diff.
- `on-nontrivial` — re-review only if the fix was substantial.
- `never` — skip.

The spec reviewer re-runs only if addressing findings changed scope or touched a `Done when` criterion.

## Step 8: Finish the task

Each round of fixes is one commit. Add its sha to the task's commits line.

Once review passes, remove `In review:` and tick the task. If `review_at: end`, leave the tasks at `In review:` and move on to the next one; they are ticked together after the final review.

Then go back to Step 1 for the next task, without stopping to ask, until none are left. Stop early only for a question the user must answer, or a state that `dev-workflow` sends elsewhere.

If the user made a decision along the way that outlives this piece of work, add it to the card's **Decisions** now, not at the end.

## Step 9: Ship gate

When every task is ticked:

1. Run the **full test suite** on this computer — the only time it runs.
2. Run lint and build on this computer too. Do not start CI for them.

   If any of these fail, add a task for the fix, take it through review like any other, and start the gate again.
3. Check the whole diff (`git diff <base>..HEAD`) for anything outside the tasks' stated scope.
4. Check that the diff adds no plans or notes to the project.
5. Push the branch and open **one pull request** for the whole change. Say in plain words what changes for the people who use it, and what was checked. Leave Notion addresses out of it.
6. Put the link on the plan's Pull request line, and update the card's **Progress**.
7. Tell the user it is ready to look over, and anything they must do after merging, such as deploying. Do not merge or deploy.

If the repository has no remote, skip the push, and tell the user which branch holds the work.

The plan stays `Approved:` until the pull request is merged. Then close it, as `../dev-workflow/references/notion.md` describes.

## Context between tasks is disposable

The plan page is sufficient to resume any task from a cold context. Do not carry state forward in your head, do not rely on remembering what task 2 did, and do not treat a compaction as data loss. Write what matters on the page.

## No narration

Do not describe the process as you go. A failure line, a diff, and a summary line are the evidence.

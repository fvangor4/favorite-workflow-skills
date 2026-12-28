# Plan page structure

One page inside the project's Notion card for each piece of planned work. `notion.md` covers how to find, read and write it.

The plan page is the single source of truth. All state lives there, not in context. Any skill can resume cold by reading it.

## Full example

Title: `Approved: Payments are never posted twice`

```markdown
- Approval: 2026-12-28, "go ahead"
- Branch: no-double-posting
- Base: 7f3a91c
- Pull request: none yet
- Contract: tests=tdd, review=spec+code, review at=per-task, rereview=always, execution=inline
- Triggers fired: money, concurrency

## Intent

- **Problem:** When a scheduled run takes too long, the next run starts before it has finished, and both post the same batch.
- **Behavior change:** A batch posts at most once, even when runs overlap.
- **Out of scope:** Changing the schedule. How retries are spaced.
- **Done when:**
	- Two runs at once over the same batch produce exactly one posting.
	- An interrupted run leaves no partial posting.
	- A single run behaves as before.

## Open questions

- [x] Should a clashing run log a warning or stay silent? Warning, no alert.
- [ ] Does anyone rely on the current double posting?

## Unknowns

- [x] Is there already a key that prevents duplicates? No, PostingBatch has only its own ID. Data/PostingRepository.cs:88
- [x] Can two runs overlap? Yes, nothing prevents it. Jobs/PostingJob.cs:21

## Tasks

- [x] Task 1: Unique key on batch and posting date, with its migration
	- Task 1 files: Migrations/, Data/PostingRepository.cs
	- Task 1 contract: execution=subagent
	- Task 1 commits: a1b2c3d, e4f5a6b
- [ ] In review: Task 2: Claim the batch before posting
	- Task 2 files: Services/PostingService.cs
	- Task 2 commits: c7d8e9f
- [ ] Task 3: Treat a clash as nothing to do, not an error
	- Task 3 files: Services/PostingService.cs, Jobs/PostingJob.cs
	- Task 3 commits: none yet

## Log

- 2026-12-28: task 1 reviewed, 1 finding (migration not reversible), fixed in e4f5a6b
```

**Number every line under a task.** Notion edits work by matching text, and a line that appears twice, such as "Commits: none yet", cannot be edited. Keep file names in task lines as plain text, without backticks, for the same reason.

## Sections

**Top lines** — approval, branch, base (the commit the branch starts from), pull request, and the rigor contract. Until approval, Approval is `waiting`. Until the first task starts, Branch and Base are both `not started`; they are filled in together. The plan's state is in the title.

**Intent** — the spec. What and why. Human-owned, stable, survives replanning. Scales with the work: a modest bugfix gets three bullets. `Done when` criteria must be *observable* — something a test or a command can check. "Works correctly" is not a criterion; "two runs at once produce one posting" is.

**Open questions** — for the **human**. Unanswered ones block approval.

**Unknowns** — for the **codebase**. Answered by `codebase-recon`, each with a `file:line` citation. A living list: append new ones during implementation rather than guessing.

**Tasks** — the plan. One behavior per task, roughly ≤3 files each, ordered so every task leaves the build green. A task has a contract line only where it differs from the plan's.

States: `[ ]` pending → `[ ] In review:` implemented, awaiting review → `[x]` reviewed and done.

**Log** — one dated line per event. Every review verdict, each finding and how it was resolved, root causes found, and any disagreement with a reviewer along with the reasoning. Reviewers never see the Log; it exists for humans and for future sessions.

## Git anchoring

Diffs are reconstructed from git rather than carried in context.

- task 1 → `git diff <base>..<last commit of task 1>`
- task N → `git diff <last commit of task N-1>..<last commit of task N>`
- whole change → `git diff <base>..HEAD`
- a single fix → `git show <that commit>`

A task lists several commits because one with review findings produces an implementation commit followed by one commit per round of fixes.

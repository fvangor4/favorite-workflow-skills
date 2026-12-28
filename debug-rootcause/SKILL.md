---
name: debug-rootcause
description: Stops patch-and-retry debugging and finds the root cause one hypothesis at a time. Dispatched by dev-workflow when the same test or symptom has failed twice. Use directly whenever a fix attempt has failed, the same failure keeps coming back, or you catch yourself stacking speculative fixes.
---

# Debug Root Cause

**Mechanical trigger:** the same test or symptom fails twice, or a fix attempt fails. Patching stops there.

## Step 1: State the hypothesis

One sentence: what you think is wrong and why it would produce this symptom.

## Step 2: Find discriminating evidence

Identify the cheapest piece of evidence that tells this hypothesis apart from the next most likely one. Gather only that: one log line, one assertion, one targeted run. Not a broad search.

## Step 3: Confirm or discard

If the evidence confirms the hypothesis, go to Step 4. If it rules it out, revert any speculative change and return to Step 1 with the next hypothesis. Do not accumulate speculative fixes.

## Step 4: Fix at the cause

Fix where the problem originates, not where it shows up. Add a regression test that fails without the fix and passes with it.

## Step 5: Record

If there is an active plan page, add one line to its **Log** naming the cause (see `../dev-workflow/references/notion.md`). If there is none, tell the user the cause. Do not write it to a file in the project. Then return to the workflow that sent you here.

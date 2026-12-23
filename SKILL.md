---
name: guided-coding-gates
description: Apply requirement-to-test gating, event-triggered guards, and a fresh-eyes review plus bounded repair pass to coding work. Use for any multi-requirement coding task built from a spec, ticket, or long feature description, for bug fixes where 'tests pass' may not mean 'correct', and for reviewing a patch against a spec, even if the user never asks for a process.
---

# Guided coding gates

A working method distilled from the PathGuided "Workhorses" preprint (Ryan Mahoney, Dec 2026, not peer reviewed; https://pathguided.com/reports/workhorses) and its pi-modulator runtime. That study wrapped a coding agent in a thin layer of gates and saw pass rates rise, mostly by catching bugs the repository's own tests could not see. This skill turns those gates into habits. It is an adaptation of the ideas, not the pi-modulator software.

The core finding to keep in mind: in the study's audit, almost every behavioral bug that guidance fixed had already passed the local test suite. Green tests were not evidence of correctness. Everything below exists to close that gap without bloating the work.

## When to use the full method

Use all of it when the task has roughly five or more distinct requirements, a long spec, or state that can go wrong between steps (files plus a database, processes, sessions, permissions, queues). For a one-line fix or a small, single-requirement change, skip the matrix and just apply the guards and a quick diff read. Heavy process on a small task wastes context and invites the regressions described under "Bounded repair".

Do not paste this whole method into the opening plan as a checklist. The study's motivation was that long upfront checklists eat context and can push a model into loops. Start with a short summary of the environment (language, test command, where the spec lives), then bring in each gate at the moment it applies.

## 1. Before editing: the Requirements-to-Test Matrix

Before touching production code, write a matrix with one row per requirement:

| # | Requirement (from the spec) | Fault or error invariant | Planned test file | Input that would expose a broken implementation |
|---|---|---|---|---|

- Cover every requirement in the spec, including the dull ones (output format, exit codes, limits). About a third of the fixes in the study were this kind of narrow detail.
- Add rows for invariants the spec implies but does not number: at-most-once delivery, ordering, cleanup on close, consistency between two stores.
- Name the test file each row will live in. At least one test file must be new or updated; relying only on existing tests is how hidden defects ship.

Show the matrix to the user briefly if they are present; otherwise keep it in your working notes and proceed.

## 2. Write tests that can fail

For each row, choose an input where a wrong implementation gives a visibly wrong answer. A test that passes for both a correct and a broken implementation proves nothing. The study's example: a validator capped output at 100 errors and had to backfill from a queue; testing a folder that simply had 100 errors "passed" while the backfill was broken. The fix was to ask for an input where a broken implementation would fail.

Prompts for finding those inputs:

- **Two writes, one logical step.** What if the process dies between them? On restart, do the file and the database agree? Test the reconciliation.
- **Child processes and pipes.** What if the worker exits but something it spawned still holds stdout or stderr open? Teardown should be bounded, not wait forever.
- **Checks done once at load.** What if the permission, config, or session changes afterward? Recheck at the point of action (for example at save).
- **Caps, truncation, pagination.** Test at the boundary and one past it, and with the source changing mid-run.
- **Clean-exit bias.** If every test exercises the happy path, add the kill, the timeout, the downgrade, the rename.

## 3. While working: four guards

These cost nothing unless the event happens. When one does, stop and handle it before continuing.

1. **Truncated write.** A file write came back cut off or shorter than intended. Re-read the file and repair it before building on it.
2. **Patching files through the shell.** Using sed, heredocs, or echo redirects to edit source. Switch to the proper edit tool; shell patching is error-prone and hard to review. (In the study's PostgreSQL case the unguided run made 559 bash patches and no direct edits.)
3. **Tests that passed, then broke.** Do not push forward. Diff what changed since the last green run and fix the cause.
4. **Green tests, diff unread.** Before treating green as done, read your own full diff. Look for leftovers, unintended edits, and rows of the matrix with no test.

## 4. Completion gate

Before saying the work is finished, certify each of these. If any fails, list what is missing and go fix it.

- Every matrix row maps to a test that passed in a run made **after the final edit**. A pass from before the last change does not count.
- At least one new or updated test file is among the passing tests.
- Baseline regression tests were not modified, weakened, skipped, or deleted to get to green.

## 5. Fresh-eyes review

Review the result as if someone else wrote it. If a subagent or fresh session is available, use it, and give it only the review packet, not your working history. Assemble the packet first:

- the spec
- the full diff
- the named invariants from the matrix
- a fixed verdict format (below)

The study found this shared setup, packet plus fixed verdict format, did most of the work in code review; model-specific rules added nothing measurable on top.

Verdict format:

```
VERDICT: approve | request changes
BLOCKING: <numbered defects, each with requirement #, file:line, and a reproducing input>
NON-BLOCKING: <optional notes>
INVARIANTS CHECKED: <each named invariant: holds / violated / not verifiable>
```

Where the software can be run, probe it live rather than only reading (in the study's case study, live psql probes during review found three bugs the grader had missed). And approve a clean patch when it is clean: a reviewer primed to always find something rejects good work, which the study saw when one custom rejection rule cut correct approvals sharply.

This same section is the whole method when the task is reviewing someone else's patch: build the packet, check the invariants, return the verdict.

## 6. Bounded repair

Fix only the blocking findings, in one pass, with the smallest edits that resolve them. Then rerun the entire matrix, not just the tests for what you touched, and re-apply the completion gate.

The bound matters. In the study, a small share of tasks that passed unguided failed under guidance, attributed to extra verification and repair turns introducing late edits that broke working code (a channel left open past its close sequence, a duplicate completion receipt). So: no opportunistic refactors during repair, no second repair loop unless the first left a blocking defect, and if a finding is uncertain, report it instead of editing for it.

## Reporting back

Keep the summary short: what was built, the matrix with pass status per row, the review verdict, what the repair pass changed, and anything left unverified. State plainly if a row could not be tested and why.

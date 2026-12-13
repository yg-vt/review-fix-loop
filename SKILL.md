---
name: review-fix-loop
description: Review changes, fix root causes and repeat full reviews until clean. Use when asked to review and fix code, run a review-fix loop, or independently validate and improve an implementation. Exclude review-only requests.
---

# Review–Fix Loop

Fix every confirmed issue in scope. **Every round with edits requires a fresh review of all changes from the original base, even if tests pass.**

## Set the scope once

Read project instructions, requirements and tests. Respect the user's scope and comparison base. Otherwise use the original task baseline when known, the merge base for a targeted branch or PR, or these local defaults.

- With pending changes, compare the working tree to the initial `HEAD`. Inspect staged changes separately and include relevant untracked files.
- With a clean tree, compare the latest commit to its first parent, or the empty tree for a root commit.
- Without Git, use a supplied diff or reliable snapshot. Report a blocker if no trustworthy boundary exists.

Keep the base fixed. Preserve unrelated work and the user's staging. Do not commit, push, stash, reset or discard changes without explicit permission.

## Repeat until clean

### 1. Review afresh

Review the cumulative diff, new files, tests, earlier fixes and affected callers. Derive expected successes and failures from the contract. Agreement alone cannot prove correctness. For stateful flows, trace reordered events, interruptions, recovery, repeated operations and changes in available evidence. Check edge cases, data integrity, concurrency, security, performance and coverage as relevant.

When authorized and available, prefer a fresh read-only reviewer on the current tree. Share the scope, base, requirements and project instructions. Withhold prior findings and proposed solutions. Wait and verify the results before editing. Otherwise make a separate pass yourself.

Keep only findings with code evidence and a credible impact. Group by root cause, prioritize by severity and recheck unresolved findings. Exclude style preferences and unrelated pre-existing issues.

### 2. Check architecture triggers

Review the architecture **before editing** whenever a finding or proposed fix meets any trigger below.

- The same business rule fails in **2 consecutive rounds**, even with different symptoms. Require a decision table.
- After an architecture review leads to a fix or refactor, the same rule fails or the same root cause resurfaces in **any later round**. Reopen the decision and require a decision table. Another local fix requires new evidence explaining why the previous approach failed.
- The same subsystem produces a new confirmed defect in **3 consecutive rounds**.
- A fix causes a related regression, multiple modules decide the same business fact, or successive patches add exceptions to the same decision. Assess these immediately.

Log failures, root causes, affected paths and outcomes each round. Count each rule and subsystem once per round across file moves. Gaps reset only consecutive counts. Keep decisions and tables by rule and root cause throughout the loop.

When triggered, pause affected edits and tell the user why. Trace ownership and compare a local fix with a concrete refactor for correctness, recurrence risk, complexity and scope. Record the decision and evidence before proceeding. Explain how any local fix covers equivalent paths. Reassess when plans or evidence change. Design concerns alone do not justify edits.

**Create or update required decision tables in the review log before editing.** Map distinct combinations of inputs, states and event sequences to expected results, side effects and checks for every in-scope path that decides or consumes the rule. Include boundaries and prohibited cases. Justify grouping equivalent cases. On recurrence, record the gap in the table, implementation or checks. Revisit all paths including new ones and retain earlier failures.

### 3. Fix and verify

When practical, reproduce the failure before fixing it. Apply the smallest root-cause fix across equivalent paths in scope. Refactor when materially safer or simpler. Preserve intended behavior and public contracts. Add regression tests. Never weaken checks to pass.

Run targeted tests and applicable project checks after fixes. Verify architecture decisions across affected paths, earlier failures and prohibited cases. Record each table row's result or verification gap. Investigate failures, distinguish pre-existing ones and try safe alternatives for unavailable checks.

Even in a clean round, confirm coverage of the final state. Reuse earlier results only when later changes cannot affect them. Rerun affected checks and distinguish reruns from reused results in the report.

Carry confirmed failures from end-of-round checks into the next full review before editing again. Continue without a round limit. Stop safely if progress stalls, requirements or permissions block a fix, or unexpected changes make the scope uncertain.

## Report the outcome

| Status | When to use it |
| --- | --- |
| `REVIEW_CLEAN` | A fresh full review of the unchanged final state finds no open issues, all required architecture decisions are documented and verified, and applicable checks pass. |
| `REVIEW_CLEAN_UNVERIFIED` | The review is clean but material validation remains unavailable. |
| `BLOCKED` or `INCOMPLETE` | The review or a required assessment is unfinished, or findings remain unresolved. |

In the user's language, briefly report the status, scope, base, round count and whether independent reviewers participated. Summarize findings and fixes by round, architecture triggers and decisions, validation commands and results, remaining issue count, risks and verification gaps.

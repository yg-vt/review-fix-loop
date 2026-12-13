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

Inspect the cumulative changes, including new files, tests and earlier fixes. Trace affected callers and contracts. Check correctness, edge cases, failure recovery, data integrity, concurrency, security, performance and test coverage as relevant.

When authorized and available, prefer a fresh read-only reviewer on the current tree. Share the scope, base, requirements and project instructions. Withhold prior findings and proposed solutions. Wait and verify the results before editing. Otherwise make a separate pass yourself.

Keep only findings with code evidence and a credible impact. Group by root cause, prioritize by severity and recheck unresolved findings. Exclude style preferences and unrelated pre-existing issues.

### 2. Check architecture triggers

Before editing, check findings and proposed fixes against these **mandatory review triggers**.

- The same business rule fails in **2 consecutive rounds**, even with different symptoms.
- The same subsystem produces a new confirmed defect in **3 consecutive rounds**.
- After an architecture review chooses a local fix, the **next round** confirms a defect with the **same root cause**. Treat the previous decision as insufficient and reassess the design. Choose another local fix only if you document new evidence explaining why the previous fix fell short and how the proposed fix covers all equivalent paths.
- A fix causes a related regression, multiple modules decide the same business fact, or successive patches add exceptions to the same decision. Assess these immediately.

Log each round's failures, root causes, affected paths and fix outcomes. Count each rule and subsystem once per round, even across file moves. A gap resets its streak.

When triggered, pause affected edits and tell the user why. Trace the rule's owner and affected paths. Compare a local fix with a concrete refactor for correctness, recurrence risk, complexity and scope. Record the decision and evidence before proceeding. If choosing a local fix, explain how it covers equivalent paths. Reassess when the plan or evidence changes. A design concern alone does not justify edits.

### 3. Fix and verify

Apply the smallest fix that addresses the root cause across all equivalent paths in scope. Refactor when materially safer or simpler. Preserve intended behavior and public contracts. Add regression tests. When practical, reproduce the failure before fixing it in the same round. Never weaken checks to pass.

Run targeted tests and appropriate project checks after fixes. Even with no findings, confirm checks cover the current state. Verify architecture decisions across affected paths, including earlier failures and prohibited cases. Investigate failures, distinguish pre-existing ones and try safe alternatives for unavailable checks.

Carry confirmed failures from end-of-round checks into the next full review before editing again. Continue without a round limit. Stop safely if progress stalls, requirements or permissions block a fix, or unexpected changes make the scope uncertain.

## Report the outcome

| Status | When to use it |
| --- | --- |
| `REVIEW_CLEAN` | A fresh full review of the unchanged final state finds no open issues, all required architecture decisions are documented and verified, and applicable checks pass. |
| `REVIEW_CLEAN_UNVERIFIED` | The review is clean but material validation remains unavailable. |
| `BLOCKED` or `INCOMPLETE` | The review or a required assessment is unfinished, or findings remain unresolved. |

In the user's language, briefly report the status, scope, base, round count and whether independent reviewers participated. Summarize findings and fixes by round, architecture triggers and decisions, validation commands and results, remaining issue count, risks and verification gaps.

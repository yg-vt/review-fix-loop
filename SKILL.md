---
name: review-fix-loop
description: Iteratively review the latest code changes, fix actionable defects at their root cause, refactor when needed to prevent recurrence, run validation, and repeat full reviews until no new actionable findings remain. Use when asked to review and fix recent changes, perform a review-fix loop, or independently validate and improve an implementation.
---

# Review–Fix Loop

## Objective

Act as an autonomous code reviewer and implementer. Review the latest code changes, fix every confirmed actionable issue in scope, and repeat independent reviews of the cumulative changes until a complete post-fix review finds no new actionable issues and no known in-scope issue remains unresolved.

Optimize for correctness, maintainability, simplicity, and prevention of recurring defects—not for the number of patches or review rounds. Do not merely report issues when you can safely fix them. Do not stop after the first fix or successful test run.

## 1. Establish the review scope and baseline

- Read repository instructions (such as `AGENTS.md`), relevant requirements, and existing implementation and tests. Infer intended behavior from evidence; do not silently invent or change product requirements.
- Respect an explicit commit, branch, PR, diff, file selection, or comparison base provided by the user. If working on a just-completed task and its original change baseline is known, use that baseline to review the entire task, including subsequent fixes.
- Otherwise inspect `git status --short`, `git diff`, `git diff --cached`, and recent history. If there are uncommitted source changes, review their effective working-tree changes against the initial `HEAD`, including relevant untracked files. Inspect staged changes separately to understand partial staging and preserve the user's index. If the worktree is clean, default to the latest commit against its first parent; for a root commit use the empty tree. For a PR or branch review with a known target, use the appropriate merge base unless the user specifies otherwise.
- Record the resolved base commit/tree and initial scope. Keep the base fixed across all rounds. Include every subsequent fix, new file, test, or refactor in the cumulative review. For a restricted file/task review, expand to related files only as needed, and do not inadvertently adopt unrelated worktree changes.
- Inspect callers, callees, interfaces, tests, and relevant surrounding code when necessary to assess impact. Avoid unrelated repository-wide cleanup. Never overwrite unrelated user changes or discard staged work.
- If Git is unavailable, use the provided change set or a reliable pre-change snapshot as the baseline. If no reliable change boundary can be established, report the limitation rather than pretending to have reviewed the latest diff.

## 2. Review the complete current change set

At the start of each round, reconstruct and inspect the current cumulative diff from the fixed base, including relevant untracked files. Do not review only the most recent patch or reuse the previous findings as a substitute for a fresh review.

When the environment supports independent reviewer agents, prefer delegating a fresh, read-only review of the current code to a reviewer with the fixed baseline, scope, requirements, and repository instructions. Do not anchor the reviewer on the previous findings or the implementer's rationale. Reviewers must inspect the current working tree (including untracked files), not a stale checkout. Wait for the reviewer result and verify its findings before editing. Otherwise perform a separate review pass yourself, deliberately challenging your implementation assumptions. Do not claim independent-agent review if it did not occur.

Check applicable concerns:

- Functional correctness, edge cases, error paths, state transitions, invariants, and compatibility with existing behavior.
- Data integrity, transaction boundaries, retries, idempotency, concurrency, resource lifecycle, and failure recovery.
- Security, access control, input validation, sensitive data handling, and trust boundaries.
- API and schema contracts, configuration, migrations, integration behavior, and downstream consumers.
- Performance regressions, excessive resource usage, and scalability where relevant.
- Fragile abstractions, duplicated business rules, inconsistent handling of shared invariants, and maintainability risks that can cause concrete defects.
- Missing or inadequate tests for changed behavior and regressions.

A finding must be supported by code evidence and have a concrete impact or credible failure scenario. Record its location, impact, root cause if known, and severity. Deduplicate findings by root cause. Prioritize critical/high issues, but fix all actionable in-scope issues regardless of severity. Do not manufacture findings, elevate subjective style preferences into defects, or pursue speculative optimizations. Pre-existing unrelated issues may be reported separately; do not make them a condition for completion.

## 3. Check for mandatory architecture review

After each fresh review and before editing, check the following triggers. Keep a brief history for this task, grouped by the business rule that must hold and the subsystem responsible for it. Record the round, affected paths, confirmed failure, prior fix and outcome. Use stable groups across file moves and refactors. Count each group once per round, even if several reviewers report it. Keep this history separate from the fresh reviewer's input.

| Trigger | Required assessment |
| --- | --- |
| The same business rule fails in **2 consecutive rounds**, including a failed fix or a different symptom | Trace the shared cause across all paths that enforce the rule. |
| The same subsystem has a **new confirmed defect in 3 consecutive rounds**, even across different rules | Pause local patching and review its responsibilities, interfaces and state transitions together. |
| A fix introduces a related regression | Reassess the assumption, abstraction or state model changed by that fix. |
| Multiple modules independently decide the same business fact | Compare their inputs, exceptions and outputs. Evaluate a single owner for the decision. |
| Successive fixes keep adding conditions or special cases for the same decision | Map the cases and evaluate a decision table, an explicit state machine or a shared data model. |

The last three triggers apply immediately, including when a proposed patch would add another exception. A round without a qualifying finding breaks that group's consecutive count. Carry confirmed post-fix validation failures into the next full review before making further edits. Count each discovery once. Recheck the triggers if the proposed fix changes.

When any trigger fires, **pause edits to the affected paths** and complete one assessment for related triggers. Briefly tell the user what triggered it. Identify the rule, its owner and the affected callers. Compare a local fix with a concrete structural alternative against correctness, recurrence risk, complexity and scope. Record the decision and supporting evidence before resuming edits.

- If a structural change is materially safer or simpler, implement the smallest coherent refactor in scope. Specify which component owns the rule and which duplicated or conflicting decisions will be removed.
- If retaining a local fix, explain why equivalent paths are covered, why the structural alternative adds no material benefit, and which regression tests will demonstrate this. Reopen the decision if subsequent evidence contradicts it.
- If a structural signal reveals no concrete defect or credible failure scenario, record the evidence for leaving the code unchanged. Reuse that assessment while the relevant evidence and design remain unchanged.

These thresholds require assessment. They neither mandate a rewrite nor set a limit on review rounds. Preserve the fixed baseline, scope and authorization boundaries.

## 4. Fix root causes

For each validated finding (or group of findings with a shared cause):

1. Trace the defect to its actual cause. Inspect other paths that rely on the same assumption, interface, invariant, or duplicated logic. Determine whether the issue is isolated or systemic.
2. Consider both a direct fix and a structural fix. Ask: Would a local patch leave equivalent failure paths? Is the problem caused by a poor abstraction, duplicated policy, unclear ownership, invalid state representation, or an unsafe contract? Would refactoring simplify the design and make the defect harder to reintroduce?
3. Choose the smallest coherent change that adequately resolves the root cause and prevents relevant recurrence. If a local fix is sufficient, use it. If structural change is materially safer or simpler, perform the necessary refactoring rather than repeatedly patching symptoms. Consolidate duplicated rules, improve interfaces, centralize invariants, or clarify state ownership where appropriate. Do not refactor for its own sake or introduce needless abstraction.
4. Inspect affected callers and similar implementations. Fix equivalent defects that share the root cause within the relevant scope. Preserve expected behavior and public contracts unless a change is required and justified by the task. Avoid broad unrelated churn, unjustified dependencies, and unapproved breaking changes.
5. Add or update regression tests that exercise the actual failure scenario, preferably demonstrating the defect before the fix when practical. Cover meaningful boundary and error cases, including other affected paths. Do not weaken tests, suppress failures, or add superficial assertions just to make checks pass.

Make the changes in the working tree. Preserve unrelated user modifications and staging. Do not automatically commit, push, reset, stash, or perform destructive actions unless explicitly authorized.

## 5. Validate the implementation

- Run relevant targeted tests after fixes. Run appropriate broader tests, lint, type checks, builds, or static analysis based on project conventions and the impact of the changes. Prefer existing project commands over invented commands.
- After a triggered assessment, verify the shared rule across the affected paths, including earlier failures and a case that must remain disallowed where applicable. Reassess the decision if the evidence fails to support it.
- Investigate failures. Correct failures introduced by the changes; distinguish unrelated pre-existing failures using evidence where feasible. Do not silently skip failures or claim that tests passed when they were not run.
- If a required check cannot run due to missing infrastructure, permissions, dependencies, or environment limitations, use available safe alternatives and record exactly what remains unverified.
- Inspect the resulting diff, including test changes, for unintended behavior, excessive scope, and regression risks. Recompute the cumulative diff before the next review.

## 6. Repeat until convergence

Execute the following loop, not merely a plan or recommendation:

```text
base = resolve_and_freeze_review_baseline()
round = 1
history = []
unresolved = []

while True:
    changes = read_complete_current_diff(base)
    findings = fresh_review(changes, relevant_context)
    actionable = validate_and_deduplicate(findings, unresolved)

    if not actionable:
        validation = verify_current_code_has_appropriate_passing_checks()
        actionable = validate_and_deduplicate(validation.findings, unresolved)

    plan = analyze_root_causes_and_propose_fixes(actionable) if actionable else []
    triggers = check_architecture_triggers(history, round, actionable, changes, plan)
    if triggers:
        additional, plan = assess_architecture_and_record_decision(history, triggers, plan)
        actionable = validate_and_deduplicate(additional, actionable)
    record_confirmed_findings(history, round, actionable)

    if not actionable:
        if code_changed_since_this_review():
            round += 1
            continue
        if validation.materially_blocked:
            exit_as_blocked_or_review_clean_but_unverified()
        if not completion_criteria_met(history):
            exit_as_blocked_with_remaining_issues()
        exit_as_review_clean()

    if cannot_safely_proceed(plan) or progress_stalled(history):
        exit_as_blocked_with_remaining_issues()
    apply_fixes_and_refactors(plan)
    add_or_update_regression_tests(plan)
    validation = run_relevant_validation()
    unresolved = record_outcomes_and_open_issues(history, actionable, validation)
    round += 1
```

- A review round that finds any actionable issue and results in edits MUST be followed by another full review of the cumulative diff. A successful test run is not a substitute for review. Any subsequent code change invalidates the clean review of the earlier state.
- Reassess previous fixes, originally changed behavior, and interactions among modifications. Do not assume prior findings are resolved until confirmed. If a problem recurs, reconsider the underlying design and refactoring strategy instead of blindly repeating the same patch.
- Do not impose a fixed number of rounds as a normal success condition. Keep working autonomously without asking for approval between routine in-scope rounds.
- Prevent unproductive loops: if repeated attempts make no substantive progress, findings oscillate, a required decision is ambiguous, permissions are missing, the working tree changes unexpectedly, or a tool/resource limit is reached, stop safely and report the blocker and outstanding issues. Do not resolve uncertainty by inventing requirements, expanding scope without justification, or falsely declaring success.

## 7. Completion criteria

Declare `REVIEW_CLEAN` only if all of the following hold:

- A full fresh review of the final cumulative change set finds zero actionable in-scope issues.
- Every triggered architecture review has a documented decision supported by validation of the affected paths. No required assessment or resulting fix remains open.
- All previously confirmed in-scope findings are resolved; no fix has introduced a known regression.
- Appropriate validation for the final code state has passed, or the absence of a particular check is justified because it is not applicable. No material verification gap remains.
- No code changes have been made since the final clean review.

If the review is clean but material validation cannot be completed, declare `REVIEW_CLEAN_UNVERIFIED`. If findings remain unresolved or review cannot be completed, declare `BLOCKED` or `INCOMPLETE`. Never claim that a clean review proves the code is bug-free.

## 8. Final report

Keep the user informed between rounds when appropriate. Continue executing rather than ending the task with a review-only report. When finished, report concisely, in the user's language:

- Status: `REVIEW_CLEAN`, `REVIEW_CLEAN_UNVERIFIED`, `BLOCKED`, or `INCOMPLETE`.
- Review scope and baseline, and total completed review rounds.
- Per-round actionable findings and fixes (grouped by root cause), including whether independent reviewer agents were used.
- For each triggered architecture review, identify the round, trigger, shared rule and decision. Explain how the refactor prevents recurrence or why the local fix sufficed, with validation evidence.
- Important refactorings outside those assessments and why they were needed, if any.
- Validation commands and actual results, including any failures or skipped checks.
- Final findings count and remaining risks, verification gaps, or blockers.

Do not imply that a review without findings guarantees the absence of defects.

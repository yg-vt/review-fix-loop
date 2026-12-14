---
name: review-fix-loop
description: Review code changes and fix confirmed defects when the user requests both review and repair. Exclude review-only requests.
---

# Review–Fix Loop

Follow the user's scope and the project's verification and stopping rules. Preserve unrelated work and the user's staging. Review and repair alone do not authorize commits, pushes, resets, stashes or deployment.

## Establish the baseline

Use the requested comparison base or the original task baseline. For a branch or PR, use its merge base with the target. For local changes, compare against the initial HEAD, including relevant staged, unstaged and untracked files. With a clean tree and no other target, review the latest commit against its parent. Outside Git, use a supplied diff or reliable snapshot. State any limitation that prevents attributing a change.

## Review and repair

Review the full requested change and trace affected callers and contracts. Prioritize findings supported by evidence and a credible impact. Group findings by root cause. Fix every confirmed defect in scope, even if the defects are independent. Leave unrelated pre-existing issues untouched.

Fix the cause across affected paths in scope. If a defect recurs or fixes keep adding exceptions, reassess where the rule belongs and whether a simpler design would resolve it. When previously independent flows begin sharing state, trace ownership, readers and writers. Consider whether narrower ownership or removing an intermediary would simplify the design. Preserve intended behavior and external contracts.

Reproduce failures when practical. Add regression coverage where it distinguishes the defect from the intended behavior. Run required project checks and verify the affected behavior. Never weaken checks to pass.

## Finish

After edits, review the affected paths and interactions with earlier fixes. Expand the review when evidence warrants it or the user requests a full pass. Reuse passing checks that still cover the final state.

Perform a final read-only review against the original goal and baseline. If it confirms an unresolved defect in scope, return to repair, rerun affected checks and repeat the final review. Report success only when the agreed scope is complete, all confirmed in-scope defects are resolved and applicable checks pass.

If blocked, try viable alternatives and finish independent work. If the blocker persists, explain what remains unresolved and why. Report material findings, fixes, verification and remaining risks in the user's language.

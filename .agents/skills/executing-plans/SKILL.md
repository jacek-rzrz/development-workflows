---
name: executing-plans
description: Use when you have a written implementation plan to execute in a separate session with review checkpoints
---

# Executing Plans

## Overview

Load plan, review critically, execute tasks in batches, report for review between batches.

**Core principle:** Batch execution with checkpoints for architect review.

## The Process

### Step 1: Load and Review Plan

1. **Verify branch:** Confirm you are NOT on main/master. If you are, stop and ask which branch to use.
2. Read plan file
3. Review critically - identify any questions or concerns about the plan
4. If concerns: Raise them with your human partner before starting
5. If no concerns: Create a todo list and proceed

### Step 2: Execute Batch

**Default batch size: 3 tasks.** Adjust based on complexity — smaller batches for risky or unfamiliar changes, larger for mechanical ones.

For each task:

1. Mark as in_progress
2. Follow each step exactly (plan has bite-sized steps)
3. Run verifications as specified
4. Mark as completed

### Step 3: Report

When batch complete, use this format:

```markdown
### Batch N Complete
**Implemented:**
- Task X: <one-line summary>
- Task Y: <one-line summary>

**Verification:**
- <test command> — PASS
- <lint command> — clean

**Status:** Ready for feedback.
```

### Step 4: Continue

Based on feedback:

- Apply changes if needed
- If partner updates the plan: re-read the plan, check whether completed tasks are affected, re-verify if so
- Execute next batch
- Repeat until complete

## When to Stop and Ask for Help

**STOP executing immediately when:**

- Hit a blocker mid-batch (missing dependency, test fails, instruction unclear)
- Plan has critical gaps preventing starting
- You don't understand an instruction
- Verification fails repeatedly
- A refactor step in the TDD mantra makes us diverge from the plan.

**Ask for clarification rather than guessing.**

## When to Revisit Earlier Steps

**Return to Review (Step 1) when:**

- Partner updates the plan based on your feedback
- Fundamental approach needs rethinking

**Don't force through blockers** - stop and ask.

## Validation

After each task, run the verification commands specified in the plan. If the plan doesn't specify commands, use the project's test runner and linter.

Expected: PASS and clean output. If either fails, fix before moving to the next task.

## Remember

- Review plan critically first
- Follow plan steps exactly
- Don't skip verifications
- Reference skills when plan says to
- Between batches: just report and wait
- Stop when blocked, don't guess

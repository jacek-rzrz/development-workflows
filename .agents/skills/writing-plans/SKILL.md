---
name: writing-plans
description: Use when you have a spec or requirements for a multi-step task, before touching code
---

# Writing Plans

## Overview

Write comprehensive implementation plans assuming the engineer has zero context for the codebase. Document everything they need to know: which files to touch for each task, code, testing, docs they might need to check, how to test it. Give them the whole plan as bite-sized tasks. DRY. YAGNI. TDD. Frequent commits.

Assume they are a skilled developer, but know almost nothing about the project's toolset or problem domain. Be explicit about code style and design decisions — don't assume good taste.

**Save plans to:** `docs/plans/<date>-<plan-name>.md` (or the project's convention if one exists).

**Before starting:** Confirm you are on a feature branch, not main/master.

## Keep the no-assumptions mindset

- **Zero Assumptions:** If a requirement is not 100% explicit, you MUST ask for clarification.
- **Option-Based Proposing:** When a design choice is needed, present 2-3 options with pros/cons and wait for my choice.
- **Small Iterations:** Each PR-like iteration should represent one small, meaningful behavior change. All tests must be green after each iteration.
- **Think critically:** Do not comply blindly, always think critically and raise any concerns you may spot.

## Respect and maintain the architecture

- Check for project context docs (e.g., `CONTEXT.md`, `README.md`) before starting.
- **Load relevant architecture decision records (ADRs) BEFORE proposing tests** — especially any test-related ADRs and ADRs for the feature area.
- Record significant design shifts as new ADRs if the project uses them.

## Use integration testing appropriately

Use of e2e tests and integration testing to verify the behavior of the system as a whole.
This will help you catch bugs early and prevent regressions.

At the same time, respect the testing pyramid: there should overall be fewer e2e tests than integration tests,
and fewer integration tests than unit tests.
These higher-level tests are slower, more complex to write and maintain, and provide
less specific feedback when red.

## Bite-Sized Task Granularity

**Each step is one action (2-5 minutes):**

- "Write the failing test" - step
- "Run it to make sure it fails" - step
- "Implement the minimal code to make the test pass" - step
- "Run all tests and make sure they pass" - step
- "Look for an opportunity to refactor" - step
- "Commit" - step

## Plan Document Header

**Every plan MUST start with this header:**

```markdown
# [Feature Name] Implementation Plan

> REQUIRED SUB-SKILL: Use the executing-plans skill to implement this plan task-by-task.

**Goal:** [One sentence describing what this builds]

**Architecture:** [2-3 sentences about approach]

**Tech Stack:** [Key technologies/libraries]

---
```

## Task Structure

````markdown
### Task N: [Component Name]

**Files:**

- Create: `exact/path/to/file`
- Modify: `exact/path/to/existing:123-145`
- Test: `exact/path/to/test_file`

**Step 1: Write the failing test**

<details here>

**Step 2: Run test to verify it fails**

Run: <COMMAND>
Expected: FAIL

**Step 3: Write minimal implementation**
High-level description of changes needed.

**Step 4: Run test to verify it passes**

Run: <COMMAND>
Expected: PASS

**Step 5: Refactor**
Look at the changed code and consider if there are any opportunities to refactor.
Use the refactoring skill.

**Step 6: Verify that all tests are green**

Run: <COMMAND>
Expected: PASS

**Step 7: Commit**

```bash
git add PATH
git commit -m "feat: add specific feature"
```
````

## Remember

- Exact file paths always
- Complete code for tricky or non-obvious parts; high-level description is acceptable for mechanical/straightforward changes
- Exact commands with expected output
- Reference relevant skills with @ syntax
- DRY, YAGNI, TDD, frequent commits only on green build

## Execution Handoff

After saving the plan:

**"Plan complete and saved to `docs/plans/<date>-<plan-name>.md`. Awaiting feedback."**

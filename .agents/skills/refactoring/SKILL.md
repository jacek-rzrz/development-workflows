---
name: refactoring
description: >-
  Use when refactoring existing code, improving code structure, reducing function length,
  extracting functions, or improving cohesion and coupling. Use when reviewing code
  for readability, maintainability, or structural quality.
---

# Refactoring

## Core Principle: Readable at Every Level

Code should read like a summary at the top level and reveal details only when you drill in.
If you must read 100 lines to understand what a function does, the function is too long.

## General Refactoring Procedure

1. **Ensure tests pass.** Run the full test suite. If no tests exist for the code you're changing, write characterisation tests first.
2. **Identify the smell.** Name the specific problem: too long, low cohesion, high coupling, unclear naming, duplication, deep nesting.
3. **Apply the smallest transformation** that addresses the smell: extract function, rename, inline, move, extract class/module, introduce parameter object.
4. **Verify tests still pass.** Run the suite after every transformation. If a test breaks, undo and try a smaller step.
5. **Repeat.** One smell at a time. Commit when a logical group of refactorings is complete.

Prefer safe, mechanical transformations (rename, extract, inline) over manual restructuring. Use IDE refactoring tools when available.

## Procedure: Decomposing Long Functions

Function length is a signal, not a rule. A ~20-line function that does one clear thing sequentially is fine. But a function longer than ~50 lines almost certainly needs extraction. When in doubt, ask: can I name the blocks?

1. **Read the function end-to-end.** Identify logical blocks — groups of lines that accomplish one sub-goal.
2. **Name each block.** If you can describe what a block does in a short phrase, that phrase is your extracted function name.
3. **Extract functions for each block.** The original function should reduce to a sequence of clearly named calls that read like a high-level recipe.
4. **Verify behavior is preserved.** Run existing tests. If none exist, write characterisation tests before extracting.

### What good looks like

**Before:** A 90-line function where you must read every line to understand the flow.

**After:** A 10-line function that calls `validateInput()`, `fetchExternalData()`, `transformResults()`, `persistToStore()`. Each extracted function is focused and independently understandable. If you want details, you double-click into the extracted function.

### Signals that a function is too long

- You need to scroll to see the whole function
- The function has comments separating "sections" — each section is a candidate for extraction
- Variables are declared at the top but only used 50 lines later
- Multiple levels of nesting (if/for/if)
- The function name is vague (e.g., `process`, `handle`, `doWork`) because it does too many things

## Principle: High Cohesion, Low Coupling

Optimising for high cohesion and low coupling directly addresses the long-function problem and extends it to modules, classes, and packages.

### Cohesion

A module has **high cohesion** when everything inside it relates to a single, well-defined responsibility. Every function, field, and type in the module serves that one purpose.

**Low cohesion smells:**
- A class/module that mixes unrelated responsibilities (e.g., validation + persistence + formatting)
- Functions that use only a small subset of the module's state — they probably belong elsewhere
- You struggle to name the module without using "and" or "manager"

**Fix:** Split the module so each resulting piece has a single clear responsibility.

### Coupling

A module has **low coupling** when it depends on as few other modules as possible, and those dependencies are through narrow, stable interfaces.

**High coupling smells:**
- Changing one module forces changes in many others
- A module reaches deep into the internals of another (e.g., accessing nested fields)
- Circular dependencies between modules
- A function takes many parameters from different domains

**Fix:** Depend on interfaces, not concrete implementations. Push dependencies inward via dependency injection. Keep public surfaces small.

### Quick Quality Check

When reviewing any code change, ask:

1. **Can I describe what this module does in one sentence without "and"?** → If not, cohesion is low.
2. **If I change this module's internals, how many other files break?** → If many, coupling is high.
3. **Does this function read like a high-level summary?** → If not, extract sub-functions.

## Gotchas

- Do NOT extract single-use one-liners into functions — that adds indirection without improving clarity.
- Do NOT refactor and change behavior at the same time. Refactoring preserves behavior. Separate the two into distinct commits.
- Do NOT create deeply nested call chains where A calls B calls C calls D for a simple operation. Extract for clarity, not for line-count targets.
- Naming matters. A poorly named extracted function is worse than an inline block with a comment. Spend time on the name.
- Always have tests green before and after refactoring. If there are no tests, write them first.

## Validation

Before and after every refactoring session:

1. Run the project's full test suite. Expected: PASS.
2. Run the project's linter if available. Expected: clean.
3. If either fails after a refactoring step, undo that step and try a smaller transformation.

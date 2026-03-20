---
name: writing-skills
description: >-
  Use when creating or reviewing agent skills.
  Use when asked to write a SKILL.md, build a new skill,
  or improve an existing skill's description or body.
---

# Writing Agent Skills

## Required Structure

```
skill-name/
├── SKILL.md          # Required. Frontmatter + instructions.
├── scripts/          # Optional. Executable code the agent can run.
├── references/       # Optional. Docs loaded on-demand via file references.
└── assets/           # Optional. Templates, config files, resources.
```

## SKILL.md Format

```markdown
---
name: skill-name          # Must match folder name. Short identifier.
description: >-           # When to activate. Agent reads ONLY this at discovery.
  One-line summary of what this skill does.
  Use when <specific trigger conditions>.
---

# Skill Title

Body: full instructions loaded only when skill activates.
```

## Progressive Disclosure

1. **Discovery** — Agent reads only `name` + `description` from all skills.
2. **Activation** — When user prompt matches description, agent loads full SKILL.md body.
3. **Execution** — Agent follows body instructions, loading `references/` files on-demand.

Keep descriptions precise (always in context). Keep body focused (loaded per-activation). Put supplementary material in `references/` (loaded only when needed).

## Writing the Description

The description is the most important line. It controls when the skill fires.

### Rules

- State **what the skill does** and **when to use it**.
- Include key terms a user would naturally say in a prompt.
- Be specific enough to avoid false triggers on unrelated prompts.
- Be broad enough to catch all relevant prompts.

### Good

```yaml
description: >-
  Roll dice with true randomness. Use when asked to roll a die
  (d6, d20, etc.), roll dice, or generate a random dice roll.
```

### Bad

```yaml
description: A skill for randomness.
```

### Testing

Design should-trigger and should-not-trigger queries. Run them. If the skill fires on the wrong prompts or misses the right ones, revise the description.

## Writing the Body

### Core Principles

1. **Add what the agent lacks, omit what it knows.** Don't explain general programming. Do explain project-specific conventions, file paths, gotchas.
2. **Design coherent units.** One skill = one concern. Don't bundle unrelated tasks.
3. **Aim for moderate detail.** Too short = agent guesses. Too long = context waste. Target 50–150 lines for most skills.
4. **Favor procedures over declarations.** Don't just state rules — give step-by-step instructions for how to follow them.
5. **Provide defaults, not menus.** Give one clear path. Don't present options unless the choice genuinely matters.

### Splitting Large Skills

If a skill needs >150 lines, split it:
- **SKILL.md** — Core procedures, checklists, key rules (~100 lines).
- **references/detailed-topic.md** — Extended examples, edge cases, loaded via file reference only when needed.

Reference syntax in SKILL.md:
```markdown
For detailed mocking guidance, see @references/mocking-guidelines.md
```

## Patterns for Effective Instructions

### Gotchas Section

Call out common mistakes the agent is likely to make:

```markdown
## Gotchas
- Do NOT import infrastructure from domain — zero dependency rule.
- Value objects should be immutable — avoid mutating methods.
- Integration tests live in a separate directory from unit tests.
```

### Templates for Output Format

When the skill produces structured output, provide the exact template:

```markdown
## Report Template
\```markdown
### Batch N Complete
**Implemented:** <list of completed tasks>
**Verification:** <test output summary>
**Status:** Ready for feedback.
\```
```

### Checklists for Multi-Step Workflows

Use ordered checklists when sequence matters:

```markdown
## Before marking complete
1. [ ] Every new behavior has a failing test written first
2. [ ] All tests pass (run project test suite)
3. [ ] Linter clean (run project linter)
4. [ ] No new imports from infrastructure in domain layer
```

### Validation Loops

Tell the agent how to verify its own work and what to do when verification fails:

```markdown
## Verify
Run the project's test suite scoped to the changed area.
Expected: PASS

If FAIL: fix implementation, not test. Re-run until green.
If ERROR: fix compilation issue first. Do not proceed with errors.
```

### Plan-Validate-Execute

For complex procedures, structure as:
1. **Plan** — Describe what to do.
2. **Validate** — Check preconditions before acting.
3. **Execute** — Do the work.
4. **Verify** — Confirm the result.

## Calibrating Control

### Match Specificity to Fragility

- **Fragile operations** (database migrations, API contracts, security) → Be very specific. Exact commands, exact file paths, exact formats.
- **Flexible operations** (naming, code style) → State the principle, let agent decide.

### Favor Procedures Over Declarations

**Declarative (weak):**
```markdown
- Domain must have zero imports from infrastructure.
```

**Procedural (strong):**
```markdown
## Adding a new domain entity
1. Create the entity in the domain model layer
2. Define the repository interface in the domain layer
3. Write failing unit tests for the domain logic
4. Verify no infrastructure imports in the domain layer
5. Implement the infrastructure adapter
```

## Bundling Scripts

When a skill needs executable code:
- Place scripts in `scripts/` within the skill directory.
- Reference from SKILL.md: "Run `./scripts/validate.sh` to check layer boundaries."
- Scripts must: no interactive prompts, support `--help`, return structured output, write clear error messages.

## Cross-Skill References

Skills can reference each other. Follow these rules:

- **Reference by name:** "Use the TDD skill" or "Use the refactoring skill." The agent will look up the skill by name.
- **Reference when the skill adds value the current skill doesn't cover.** E.g., a DDD skill referencing TDD for test writing, or a planning skill referencing refactoring for cleanup steps.
- **Avoid circular dependencies.** If skill A says "always use skill B" and skill B says "always use skill A", neither can be followed independently. One should be primary, the other supplementary.
- **Don't duplicate content across skills.** If TDD covers test design, other skills should reference TDD, not restate the rules.

## Anti-Patterns

- **Persuasion content.** Don't argue *why* the agent should follow instructions. It will follow them. Just state the instructions.
- **Language-specific bodies.** Keep SKILL.md language-agnostic. Put language-specific examples in `references/` files (e.g., `references/examples-go.md`, `references/examples-typescript.md`).
- **Stub files.** A 6-line reference file with no real content wastes discovery context. Flesh out or delete.
- **Broad descriptions.** "Use for any feature" triggers on everything. Be specific about when.
- **Broken cross-references.** Don't reference skills or files that don't exist.
- **Massive single files.** >200 lines in SKILL.md means you need progressive disclosure via `references/`.
- **Project-specific paths hardcoded in generic skills.** Use generic placeholders (e.g., `domain/model/`) or say "follow the project's convention." Put project-specific paths in project config, not in portable skills.

# Writing Effective Skill Instructions

## Recommended structure

```markdown
---
name: example-skill
description: Explains what the skill does and when the agent should use it.
---

# Skill Name

## Purpose
Describe the task this skill supports.

## Use this skill when
- Relevant condition one
- Relevant condition two

## Do not use this skill when
- Out-of-scope condition

## Required inputs
- Input one
- Input two

## Workflow
1. Inspect the inputs.
2. Clarify assumptions.
3. Plan the work.
4. Execute in small stages.
5. Validate the result.

## Output requirements
Describe the expected deliverable.

## Quality checklist
- [ ] Requirement one
- [ ] Requirement two

## Failure handling
Explain what to do when inputs or tools are missing.
```

This is an illustrative structure, not a guarantee that the frontmatter or exact syntax is valid for every agent. Adapt it to the target platform's current schema.

## Writing principles

- Use verbs and concrete actions.
- Avoid contradictory rules.
- Specify what to inspect before editing.
- State which assumptions are acceptable.
- Define what success looks like.
- Tell the agent how to report limitations.
- Keep examples generic and safe.

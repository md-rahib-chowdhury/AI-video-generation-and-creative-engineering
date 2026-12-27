# Agent Configuration

## Configuration goals

A good agent configuration should make the project understandable while limiting accidental changes.

Include:

- Project purpose
- Directory map
- Development commands
- Style conventions
- Testing commands
- Important constraints
- Files or folders that should not be modified
- Definition of done

## Example project instruction

```text
Project purpose:
[Describe the project.]

Before editing:
- Inspect the relevant files.
- Explain the proposed changes.
- Identify risks and assumptions.

Implementation:
- Keep changes focused.
- Follow existing conventions.
- Do not add dependencies without explaining why.

Validation:
- Run relevant tests or checks.
- Report commands and results.
- List files changed and any remaining limitations.

Safety:
- Never expose secrets.
- Do not delete or overwrite unrelated user data.
```

Adapt this example to the instruction-file format supported by the agent. Do not assume the same file name or syntax works in every tool.

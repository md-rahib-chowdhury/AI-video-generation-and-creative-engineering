# Task Design for Coding Agents

## A reliable task brief

Use this structure:

1. **Goal:** What outcome is required?
2. **Context:** What project and files are involved?
3. **Inputs:** Which assets, references, or data may be used?
4. **Constraints:** What must not change?
5. **Deliverables:** What files or behavior should exist?
6. **Acceptance criteria:** How will success be checked?
7. **Validation:** Which tests or manual checks should run?

## Example

```text
Goal:
Create a reusable, documented workflow for [generic task].

Context:
Inspect the existing project before proposing changes.

Constraints:
- Do not modify unrelated files.
- Do not include private assets or credentials.
- Keep configuration examples generic.

Deliverables:
- Implementation files
- Setup instructions
- Troubleshooting notes

Acceptance criteria:
- A new user can follow the setup guide.
- The workflow can be tested with sample inputs.
- Limitations are documented.
```

## Iteration

For large tasks, work in stages: inspect, plan, implement, validate, document. Avoid asking an agent to make many unrelated changes in a single instruction.

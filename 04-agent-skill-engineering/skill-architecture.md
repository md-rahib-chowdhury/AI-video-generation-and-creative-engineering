# Skill Architecture

## Typical package layout

The exact discovery path and metadata rules depend on the agent. A generic package might look like:

```text
example-skill/
├── SKILL.md
├── references/
│   ├── workflow-guide.md
│   └── quality-checklist.md
├── templates/
│   └── task-template.md
└── scripts/
    └── validate_example.py
```

## Responsibilities

- `SKILL.md`: Purpose, when to use the skill, workflow, constraints, and references.
- `references/`: Detailed material that is useful only for relevant tasks.
- `templates/`: Reusable structures for outputs.
- `scripts/`: Optional deterministic helpers. Keep scripts small and explain dependencies.

## Design principles

1. Keep the main instructions focused.
2. Put long reference material in separate files.
3. State when the skill should and should not be used.
4. Define expected inputs and outputs.
5. Include a validation checklist.
6. Avoid conflicting instructions.
7. Never embed secrets or private user data.

# Skill Quality and Maintenance

## Quality dimensions

- Discoverability
- Focus
- Clarity
- Correctness
- Reusability
- Safety
- Maintainability
- Output consistency

## Maintenance routine

- Review the target agent's skill format after major releases.
- Re-test representative tasks after model or agent changes.
- Remove stale references.
- Keep examples aligned with current tool behavior.
- Document known limitations.
- Use semantic versioning if distributing the skill.
- Keep a changelog for meaningful behavior changes.

## Avoid overengineering

A skill should solve a repeatable problem. Do not add scripts, references, or complex routing unless they materially improve reliability.

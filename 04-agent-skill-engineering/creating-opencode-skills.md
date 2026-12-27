# Creating Skills for OpenCode

## Important

OpenCode's skill discovery paths and metadata requirements are version-dependent. Confirm the current format in the official OpenCode documentation before publishing or installing a skill.

## Development process

1. Choose one narrow task the skill should improve.
2. Review OpenCode's current skill documentation.
3. Create the skill in the documented discovery location.
4. Write the required skill metadata and instruction file using the current schema.
5. Explain the trigger conditions: when the skill is relevant and when it is not.
6. Add a clear step-by-step procedure.
7. Include quality criteria and failure handling.
8. Add reference files only when they provide useful depth.
9. Restart or refresh the agent if required by the current implementation.
10. Ask OpenCode to identify and use the skill on a controlled test task.
11. Inspect whether the skill was discovered and whether its instructions were followed.

## Test cases

- A task that should activate the skill
- A similar task that should not activate it
- An incomplete request
- A task with conflicting constraints
- A task requiring the skill's quality checklist

## Common problems

- Incorrect directory or metadata
- Skill name does not match discovery rules
- Instructions are too broad
- Trigger description is vague
- Main file is too long
- Referenced files are missing
- Agent/model does not follow a required step

Always verify against the current OpenCode documentation: https://opencode.ai/docs/

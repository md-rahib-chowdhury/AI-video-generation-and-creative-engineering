# Creating Skills for Claude Code

## Important

Claude Code's skill format and discovery locations are defined by Anthropic and may evolve. Follow the current official documentation for required frontmatter, folder placement, and invocation behavior.

## Development process

1. Select a focused task.
2. Read the current Claude Code skills documentation.
3. Create a skill directory in a supported location.
4. Add the required `SKILL.md` file and valid metadata.
5. Write a concise description that makes the skill's purpose and activation conditions clear.
6. Add the workflow, constraints, and output expectations.
7. Move detailed references into supporting files when appropriate.
8. Add scripts only when deterministic execution is genuinely useful.
9. Open a test project and confirm Claude Code can discover the skill.
10. Test automatic discovery and explicit invocation where supported.
11. Review the output and refine the skill.

## Test cases

- Directly relevant task
- Adjacent but irrelevant task
- Ambiguous task
- Task missing required inputs
- Task that tests safety and scope constraints

## Quality checks

- Metadata follows the current schema.
- The skill is stored in a supported location.
- Description is specific.
- Instructions are actionable.
- References resolve correctly.
- No private assets or secrets are included.

Official documentation: https://docs.anthropic.com/en/docs/claude-code/skills

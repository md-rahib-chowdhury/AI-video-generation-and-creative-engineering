# Cross-Agent Skill Compatibility

A skill written for one agent may not work unchanged in another. Discovery paths, metadata, tool permissions, context loading, and invocation behavior can differ.

## Portable content

These elements are often reusable after review:

- Task methodology
- Checklists
- Prompt templates
- Reference guides
- Output schemas
- Evaluation cases

## Platform-specific content

These may require adaptation:

- Directory and discovery conventions
- Required metadata/frontmatter
- Tool names and permissions
- Invocation syntax
- Script execution behavior
- Context-loading rules

## Recommended approach

1. Keep the core workflow platform-neutral where possible.
2. Maintain a small adapter or packaging layer for each agent.
3. Validate each package against the official platform documentation.
4. Test on both agents independently.
5. Document differences instead of claiming universal compatibility.

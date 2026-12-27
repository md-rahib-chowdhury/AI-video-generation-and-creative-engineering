# Example Workflow Patterns

These are generic reference patterns, not descriptions of a specific private production project.

## Pattern A: Local agent + cloud video service

```text
Creative brief
  -> OpenCode / Claude Code assists with planning
  -> Shot list and prompts
  -> Cloud video generation
  -> Human review
  -> Editing and export
```

## Pattern B: Local model-assisted workflow

```text
Creative brief
  -> Local language model via Ollama
  -> Prompt and metadata preparation
  -> Compatible local generation workflow
  -> Review and post-production
```

## Pattern C: Skill-assisted creative task

```text
Task request
  -> Agent discovers relevant skill
  -> Skill applies defined procedure
  -> Agent creates draft deliverables
  -> Human checks quality and constraints
  -> Final approved output
```

For each implementation, document the actual tools, versions, inputs, outputs, and limitations.

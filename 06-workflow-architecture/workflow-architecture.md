# Workflow Architecture

## Separate the workflow into layers

1. **Creative planning:** Brief, storyboard, shot list.
2. **Agent assistance:** Research, prompt drafting, scripts, documentation.
3. **Generation:** Local model or cloud video service.
4. **Post-production:** Editing, typography, sound, color.
5. **Validation:** Visual, technical, rights, and platform checks.
6. **Delivery:** Export, archive, and documentation.

## Architecture principles

- Keep each stage replaceable.
- Store inputs and outputs explicitly.
- Record model and tool versions.
- Make failures visible.
- Avoid hidden dependencies on a single machine.
- Keep credentials separate from project files.
- Require human approval for destructive actions and publication.

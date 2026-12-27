# Safe Agent Operation

## Before an agent acts

- Use Git and create a checkpoint.
- Confirm the working directory.
- Review the proposed plan.
- Understand commands that install, delete, move, or overwrite files.
- Keep secrets outside the repository.
- Use least-privilege permissions.

## During work

- Approve only actions relevant to the task.
- Inspect diffs frequently.
- Stop if the agent moves outside the intended project scope.
- Do not paste credentials into prompts.
- Avoid running untrusted scripts.

## After work

- Review all changed files.
- Run tests.
- Check for secrets and large generated assets.
- Confirm no private product material was added.
- Commit only intentional changes.

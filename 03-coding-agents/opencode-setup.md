# OpenCode Setup

## Purpose

OpenCode is an AI coding agent that can work with project files and configured model providers.

## General setup

1. Install OpenCode using the current official installation instructions.
2. Open a terminal in a test project directory.
3. Launch OpenCode and confirm it starts.
4. Configure a provider using the current OpenCode documentation.
5. If using a local Ollama model, confirm Ollama is running and the selected model is available.
6. Configure the provider endpoint and model identifier using the schema supported by your OpenCode version.
7. Start with a read-only task, such as asking the agent to summarize the project structure.
8. Test a small, reversible change in a disposable project.

## Working with a repository

- Start with a clean Git working tree.
- Ask the agent to inspect before editing.
- Request a plan for large changes.
- Set clear file and behavior constraints.
- Review diffs before accepting changes.
- Run tests and inspect the final result.

## Configuration hygiene

Do not commit API keys, local endpoints that expose private services, machine-specific paths, or personal configuration files. Use environment variables or local configuration excluded by `.gitignore` where supported.

## Verify

Check the installed version, provider status, model response, tool permissions, and whether changes are actually written to the intended project.

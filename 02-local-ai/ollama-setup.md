# Ollama Setup

## Purpose

Ollama provides a local runtime and API for supported language models.

## General setup process

1. Download the installer for your operating system from the official Ollama website.
2. Install and launch Ollama.
3. Open a terminal and verify the command is available:
   ```powershell
   ollama --version
   ```
4. Browse the current model library and select a model that fits your hardware and task.
5. Download a model using its current documented model name:
   ```powershell
   ollama pull <model-name>
   ```
6. Start an interactive session:
   ```powershell
   ollama run <model-name>
   ```
7. Verify the local API is responding using the official API documentation.
8. Record the model tag, runtime version, context configuration, and machine specifications.

## Windows storage planning

If model storage needs to be placed on another drive, follow the current official Ollama instructions for configuring its model directory. Set the environment variable using the method appropriate to the installed version and restart the Ollama application/service as required.

Do not move active model files manually while Ollama is running. Confirm the new location is being used before deleting any old copy.

## Connecting a coding agent

A coding agent may support Ollama through a provider configuration or OpenAI-compatible local endpoint. Use the agent's current documentation for the exact configuration schema. Keep credentials and local-only settings out of public commits.

## Validation

- The model downloads successfully.
- A basic prompt receives a response.
- The model appears in the runtime's process/list command.
- GPU/CPU usage matches expectations.
- The agent can reach the configured local endpoint, if applicable.

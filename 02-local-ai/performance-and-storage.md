# Performance and Storage

## Organize local model files

Separate:

- Model weights
- Runtime cache
- Temporary/intermediate files
- Project configuration
- Final outputs

Use a drive with sufficient free space and avoid placing active model data in folders that are regularly cleaned.

## Performance tuning sequence

1. Confirm the correct model and runtime are active.
2. Measure baseline response time and memory use.
3. Close unnecessary GPU-heavy applications.
4. Test supported quantization or offload settings.
5. Adjust context length to the task.
6. Change one setting at a time.
7. Repeat the same benchmark prompts.

## Monitoring

On Windows, Task Manager and vendor GPU utilities can help observe CPU, RAM, GPU, and VRAM usage. Use the runtime's own process information as well; utilization alone does not prove that a model is fully GPU-resident.

## Safety

Do not download model files from untrusted mirrors. Verify licenses and checksums when provided by the publisher.

# Local AI Troubleshooting

| Symptom | Checks |
|---|---|
| Model download fails | Network, disk space, model tag, service status |
| Model will not load | RAM/VRAM, model format, runtime compatibility, file integrity |
| Slow responses | CPU/GPU placement, context size, other GPU workloads |
| Out-of-memory error | Reduce context/batch/size; use supported quantization or a smaller model |
| API connection refused | Runtime status, host, port, firewall, endpoint |
| Agent cannot use local model | Provider configuration, API format, model identifier, tool-call support |
| Model stored on wrong drive | Runtime environment settings and service restart |

## Debugging method

1. Capture the exact error.
2. Record tool and model versions.
3. Reproduce with the simplest possible prompt.
4. Check service logs and runtime status.
5. Change one setting.
6. Retest and document the result.

Do not publish logs containing tokens, local usernames, private paths, or personal information without sanitizing them.

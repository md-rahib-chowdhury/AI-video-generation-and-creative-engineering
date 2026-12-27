# Hardware Planning for Local AI

## Key resources

- **VRAM:** Often the limiting factor for GPU inference and generative workloads.
- **System RAM:** Supports model loading, CPU offload, and other running applications.
- **Storage:** Model files, caches, temporary data, and outputs can require substantial capacity.
- **GPU compute:** Affects generation speed, but software compatibility also matters.
- **CPU:** Important for preprocessing, orchestration, and CPU-based inference.

## Before installing

1. Record GPU model and VRAM.
2. Record system RAM.
3. Check free disk space.
4. Confirm driver and runtime compatibility.
5. Review the model's official hardware guidance.
6. Leave headroom for the operating system and other applications.

## Avoid common assumptions

- Model download size is not the same as peak runtime memory.
- A GPU being detected does not guarantee every operation runs on the GPU.
- More context length can increase memory use.
- Quantization can reduce memory requirements but may affect quality.
- Benchmarking while other GPU applications are running can mislead.

## Record your environment

Keep a private or sanitized hardware note with OS, CPU, GPU, VRAM, RAM, storage, driver, runtime, and model versions.

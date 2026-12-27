# Local AI Video Generation

## Purpose

Run video-generation models on hardware you control. Local generation can offer greater control over files and repeatability, but performance depends heavily on the model, memory requirements, software stack, and GPU.

## Before choosing a model

Check:

- GPU model and dedicated VRAM
- System RAM
- Available disk space (model weights and intermediate files can be large)
- Operating system and driver compatibility
- Model license and permitted use
- Supported resolution, frame count, frame rate, and conditioning methods
- Whether the model supports text-to-video, image-to-video, or both

Do not assume a model will fit because its download size is smaller than available VRAM. Runtime memory use can be substantially higher.

## General workflow

1. **Select a model:** Match its documented requirements to your hardware and intended output.
2. **Read the official setup guide:** Use the model author's recommended installation method and compatible dependencies.
3. **Prepare storage:** Keep model weights, cache, temporary frames, and final exports in clearly separated folders.
4. **Load a small test:** Begin with a short, low-resolution generation using a simple prompt.
5. **Validate the pipeline:** Confirm that inference completes and the output can be opened.
6. **Increase complexity gradually:** Raise resolution, frame count, or batch size one variable at a time.
7. **Record settings:** Save model version, prompt, seed (if supported), dimensions, frame count, and runtime.
8. **Review and finish:** Inspect frames, remove unusable generations, and complete editing in a dedicated editor.

## Performance considerations

- Use the model's recommended precision and memory-saving options.
- Reduce resolution or frame count before changing multiple settings at once.
- Avoid running several GPU-heavy applications simultaneously.
- Monitor VRAM, RAM, disk activity, and GPU utilization.
- Keep enough free disk space for model files and intermediate outputs.
- Prefer documented optimizations; unsupported flags can cause silent quality or stability problems.

## Reproducibility record

For each test, record:

| Field | Example |
|---|---|
| Model and version | Name / revision |
| Runtime | Official runtime and version |
| Hardware | GPU, VRAM, RAM |
| Input type | Text-to-video / image-to-video |
| Resolution | Width × height |
| Frames / FPS | Values used |
| Seed | If supported |
| Settings | Relevant documented parameters |
| Result | Pass / fail and observations |

## Limitations

Local video generation may be slower than cloud services, may require substantial storage, and may produce inconsistent motion or visual artifacts. Results vary by model and hardware. Always check the model license before using generated outputs commercially.

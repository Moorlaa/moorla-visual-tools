# Local Apple Silicon GPU profiling

Documentation entry: 3 December 2026. These figures come from retained local profiling records, not a new inference run performed for this portfolio audit.

## Recorded image inference

RealVisXL V4.0 Lightning img2img inference through PyTorch MPS/Metal on an Apple M3 Pro with 36 GB unified memory:

| Image dimensions | Warmup | Measured inference | Model loading, separate |
| --- | ---: | ---: | ---: |
| 1280 × 720 | 17.25 s | 17.54 s | 8.29 s |
| 1024 × 576 | 13.05 s | 13.12 s | 8.80 s |

Each row records one measured, synchronized inference after one complete warmup. The runs used stage instrumentation, batch size one, FP16, PyTorch SDPA and a tiled VAE. The different dimensions are separate workloads, not an optimization comparison on the same workload. Model loading is excluded from measured inference time. These observations do not establish an average, tail latency, video throughput or a production service time.

The reports identify PyTorch 2.15.0, MPS, RealVisXL revision `39b41eff57c9d10c62119590901d6771863b426d` and the fixed SDXL VAE revision `207b116dae70ace3637169f1ddd2434b91b3a8cd`. Input and model identities are retained alongside hashes of the result images. The source frame, prompts, seed, working configuration and implementation remain private.

A retained environment preflight identifies the M3 Pro's 14 GPU cores, macOS 15.8.3, arm64, Python 3.13.16, Diffusers 0.33.1 and Transformers 4.51.3. Those environment versions are corroborating records, not an immutable lockfile embedded in each inference receipt.

## What the comparison did not establish

At 1280 × 720, a variant with VAE tiling disabled recorded 17.45 s and a UNet variant using channels last memory format recorded 18.40 s. Both changed output pixels relative to the tiled baseline. With one measured sample per variant, these timings do not demonstrate a useful or lossless speedup. Memory values in the reports are allocator/driver snapshots, not peaks or minimum VRAM requirements.

The completed reports contain no explicit execution timestamps or hash of the executed benchmark source. Their session/file context associates them with this local profiling work; filesystem dates are not treated as execution timestamps. The current benchmark source changed between retained runs, so it is not claimed byte identical to both executed versions.

Separate failed or incomplete backend probes and a synthetic microbenchmark of a single module are excluded from the completed inference figures. The current audit checked the saved image hashes against the completed records; it did not rerun inference.

## Evidence boundary

These are limited local SDXL image inference observations. They do not measure text to video generation, complete video rendering, cloud cost, CUDA equivalence or artistic acceptance of the Mac port. Native compositor checks and the [historical Kaggle demonstrations](kaggle-video-excerpts.md) have separate provenance.

The two complete report SHA-256 identities are:

- 1280 × 720: `08940e64d197b9ae264175f1edf66999deca44d3ce93b4b7c49426ac321e2ee4`
- 1024 × 576: `df20113d5661614800c73d839dfdf16d56bfbae132dd39b0cafe4383c4c2d8bd`

Logs, source and working media are retained privately. Publishing these observations grants no licence to the proprietary editing algorithm, prompts, implementation or working materials.


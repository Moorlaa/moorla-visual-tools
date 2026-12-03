# Source footage and an img2img burst

A selected frame from the native Apple Silicon port of my audiovisual processing workflow. RealVisXL performs the image transformation; my own pipeline controls musical timing, source-frame selection and composition.

| Source frame | AI burst result |
| --- | --- |
| <img src="../media/burst-alley-source.jpg" alt="Source alley with lights, building facades and foliage" width="400"> | <img src="../media/burst-alley-result.jpg" alt="Alley transformed by img2img with bare branches across the original perspective" width="400"> |

The result introduces bare branches and a darker treatment around the alley's main perspective and facade arrangement. Fine lamp, sign and architectural details regenerate. This is a selected still comparison; it does not establish full-sequence temporal quality or exact geometric preservation.

## Provenance

- Source: corresponding prepared footage, frame **118** at **4.9167 s**, decoded from the source identified in the retained execution record.
- Result: frame **92** at **3.8333 s**, decoded from the author's supplied five-second MP4. The retained per-frame trace links it to source frame 118; the source and output clocks differ.
- Recorded inference: **RealVisXL V5.0 Lightning**, an SDXL-family model, using **MPS on Apple Silicon**. The private source and result hashes were checked against the execution records.
- The displayed source JPEG is a view copy decoded from that source video, rather than a separately retained model-input bitmap. Both panels are proportionally reduced to 640 × 360 from 1920 × 1080 frames, without selective retouching.

Selected and documented on **3 December 2026**. This later native run is separate from the [historical audiovisual excerpts](kaggle-video-excerpts.md), the [Synomorph generation-service workflow](https://github.com/Moorlaa/synomorph-showcase) and the [RealVisXL V4 image-latency profiling](apple-silicon-profiling.md). It is not a CUDA, cloud-video or text-to-video benchmark.

Only these selected stills are distributed here. Working footage, music, prompts, configuration and implementation remain private. Underlying model terms apply separately from my proprietary processing methods.

## Final example: road and woodland

| Source frame | AI burst result |
| --- | --- |
| <img src="../media/burst-road-source.jpg" alt="Soft source footage of a road at night" width="400"> | <img src="../media/burst-road-result.jpg" alt="Road img2img burst with pale trees around the vanishing point" width="400"> |

The woodland treatment follows the road's vanishing-point composition. The source footage is visibly soft, and the result retains that softness; lane and streetlight details change. It illustrates the transformation rather than a sharpness or fidelity result.

The same native run record maps **source frame 29 at 1.2083 s** to **result frame 14 at 0.5833 s**. Both panels are proportionally reduced to 640 × 360 from the corresponding 1920 × 1080 frames. The source JPEG is a decoded source-video view, not a separately retained model-input bitmap. Model and provenance limits above also apply to this final example.

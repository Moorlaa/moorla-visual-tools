# Moorla visual tools

I build audiovisual software that connects model output, source footage and musical structure. My work spans a proprietary algorithm for music driven editing, native macOS video applications, interactive visual instruments and local diffusion prototypes.

## Source footage and original visual processing

| Before img2img | After processing and finishing |
| --- | --- |
| <img src="https://raw.githubusercontent.com/Moorlaa/synomorph-showcase/main/media/planet-before.jpg" alt="Generated planet footage before img2img" width="400"> | <img src="https://raw.githubusercontent.com/Moorlaa/synomorph-showcase/main/media/selected-planet-img2img.jpg" alt="Planet scene after proprietary img2img and finishing" width="400"> |

**Generated footage through Synomorph → proprietary img2img and music led finishing.** Synomorph integrates the external generation service; RealVisXL supplies diffusion processing within my own editing/compositing workflow. The pair follows the recorded correspondence between source and output frames. It is a creative comparison; exact pixel alignment between model input and output is not established. [Comparison and provenance](https://github.com/Moorlaa/synomorph-showcase/blob/main/docs/selected-frames.md).

[Two further source/result comparisons](https://github.com/Moorlaa/synomorph-showcase/blob/main/docs/selected-frames.md#forest-to-industrial-scenes) document forest footage transformed into industrial scenes. The reconstructed source timing is explicit for each comparison.

## Native img2img burst

| Source frame | AI burst result |
| --- | --- |
| <img src="media/burst-alley-source.jpg" alt="Original alley source frame" width="400"> | <img src="media/burst-alley-result.jpg" alt="Native img2img result with bare branches across the alley" width="400"> |

A later Apple Silicon run using **RealVisXL V5.0 Lightning** within my own timing and composition pipeline. Source and result are traced to the retained execution record. Fine scene details regenerate; this selected still does not establish temporal quality. [Frame correspondence and provenance](docs/img2img-bursts.md).

## Continuous audiovisual demonstrations

[Watch three original RealVisXL visual excerpts](https://github.com/Moorlaa/moorla-visual-tools/blob/main/docs/kaggle-video-excerpts.md), preserving original music, timing and frame order. They show my proprietary music led editing and audiovisual finishing. Historical outputs, later notebook runs and native applications retain separate execution histories. Kaggle supplied CUDA compute for the notebook workflow; the editing algorithm is my own.

## Local Apple Silicon profiling

[Recorded MPS/Metal image inference measurements](docs/apple-silicon-profiling.md) document RealVisXL V4.0 Lightning latency on an M3 Pro, with limited sample counts and retained model/output identities. These are separate from native compositor validation, historical creative outputs and benchmarks for cloud text to video generation.

## Applications and prototypes

My work covers the native interfaces and the processing paths behind them: source preparation, musical and media clocks, multi source editing, GPU composition, asset reuse and verification of the exported file.

| Project | Engineering focus | Format |
| --- | --- | --- |
| [Moorla Kaggle](docs/moorla-kaggle.md) | Notebook to native port; musical/source alignment; Metal composition; sample verified export | macOS app, versioned verification records |
| [Moorla Studio](docs/moorla-studio.md) | Full track planning; reproducible excerpts; source bounds and manual controls | macOS prototype, version 0.2 |
| [Recession Visual Synth](docs/recession-visual-synth.md) | Configurable audio/scene processing; particle rendering; browser/native boundary | Web/Tauri prototype |
| [Visual Grain, Terminal Diaries and Terminal Universe](docs/visual-experiments.md) | Performance interfaces; prepared versus live generation; media and inference orchestration | Research prototypes |

## What I worked through

**Preserving intent across a port.** The workflow derived from the notebook has a musical timeline, source playback decisions and stateful visual effects. I separated these concerns so an excerpt retains the track's timing, source intervals remain enforceable and a faithful preview reconstructs the relevant visual state.

**Treating media as data with an identity.** Footage preparation, scene analysis, color matching and generated assets have different reuse rules. Their caches track the inputs relevant to each stage. Original and prepared files retain a traceable relationship throughout rendering.

**Checking the deliverable.** The Kaggle export path compares decoded output audio with the requested source samples and records correspondence between source and output frames. Regression tests also exercise fractional timing, opposite phase stereo, short source intervals, source changes and decoder cleanup.

On **27 November 2026**, the shared Moorla Python suite completed **117 tests: 114 passed and 3 device specific checks skipped**, with zero failures. Both local app binaries matched their release manifests. Recession Visual Synth passed a fresh TypeScript/Vite production build; its detail page includes the actual interface running a local procedural scene. [Validation and evidence scope](docs/validation.md).

**Stack:** Swift/SwiftUI, Python, Metal, PyTorch, FFmpeg, OpenCV, React, TypeScript, Three.js and Tauri.

Documentation and selected media showcase. Native application source, prompts, credentials and working source media are not distributed here. Selected outputs are published with permission.


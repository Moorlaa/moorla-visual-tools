# Moorla visual tools

I build audiovisual software that connects model output, source footage and musical structure. My work spans a proprietary algorithm for music driven editing, native macOS video applications, interactive visual instruments and local diffusion prototypes.

## Original Kaggle video excerpts

[![Original Kaggle / RealVisXL film excerpt: city transformation](media/kaggle-realvisxl-city-transformation.jpg)](https://github.com/Moorlaa/moorla-visual-tools/raw/refs/heads/main/media/kaggle-realvisxl-city-transformation.mp4)

[**Watch the selected RealVisXL video excerpts**](https://github.com/Moorlaa/moorla-visual-tools/blob/main/docs/kaggle-video-excerpts.md). These historical outputs combine RealVisXL image processing with my own algorithm for music driven editing and audiovisual finishing.

The excerpts come from the earlier Kaggle workflow. Native applications, later notebook revisions and the separately documented image processing run retain their own execution histories.

## Local Apple Silicon profiling

[Recorded MPS/Metal image-inference measurements](docs/apple-silicon-profiling.md) document RealVisXL V4.0 Lightning latency on an M3 Pro, with limited sample counts and retained model/output identities. These are separate from native compositor validation, historical creative outputs and text-to-video/cloud benchmarks.

## Applications and prototypes

My work covers the native interfaces and the processing paths behind them: source preparation, musical and media clocks, multi source editing, GPU composition, asset reuse and verification of the exported file.

| Project | Engineering focus | Format |
| --- | --- | --- |
| [Moorla Kaggle](docs/moorla-kaggle.md) | Notebook to native port; musical/source alignment; Metal composition; sample verified export | macOS app, version 1.1 |
| [Moorla Studio](docs/moorla-studio.md) | Full track planning; reproducible excerpts; source bounds and manual controls | macOS prototype, version 0.2 |
| [Recession Visual Synth](docs/recession-visual-synth.md) | Configurable audio/scene processing; particle rendering; browser/native boundary | Web/Tauri prototype |
| [Visual Grain, Terminal Diaries and Terminal Universe](docs/visual-experiments.md) | Performance interfaces; prepared versus live generation; media and inference orchestration | Research prototypes |

## What I worked through

**Preserving intent across a port.** The notebook derived workflow has a musical timeline, source playback decisions and stateful visual effects. I separated these concerns so an excerpt retains the track's timing, source intervals remain enforceable and a faithful preview reconstructs the relevant visual state.

**Treating media as data with an identity.** Footage preparation, scene analysis, color matching and generated assets have different reuse rules. Their caches track the inputs relevant to each stage. Original and prepared files retain a traceable relationship throughout rendering.

**Checking the deliverable.** The Kaggle export path compares decoded output audio with the requested source samples and records frame/source correspondence. Regression tests also exercise fractional timing, opposite phase stereo, short source intervals, source changes and decoder cleanup.

On **27 November 2026**, the shared Moorla Python suite completed **117 tests: 114 passed and 3 device specific checks skipped**, with zero failures. Both local app binaries matched their release manifests. Recession Visual Synth passed a fresh TypeScript/Vite production build; its detail page includes the actual interface running a local procedural scene. [Validation and evidence scope](docs/validation.md).

**Stack:** Swift/SwiftUI, Python, Metal, PyTorch, FFmpeg, OpenCV, React, TypeScript, Three.js and Tauri.

Documentation and selected media showcase. Native application source, prompts, credentials and working source media are not distributed here. Selected outputs are published with permission.

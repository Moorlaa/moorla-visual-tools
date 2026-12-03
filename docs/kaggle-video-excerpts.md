# Original audiovisual workflow: video excerpts

Selected excerpts from my original visual processing workflow using **RealVisXL**, combined with my own algorithm for music timed editing and compositing. They show how I connect image transformation, visual treatment and musical structure into finished audiovisual work. The implementation remains private.

Each clip is a continuous passage from an existing video, with its original soundtrack. Frame order and timing are preserved. The web copies are scaled and encoded for playback at 24 fps.

Start with City transformation, then Performance study. Select a poster to open or download the MP4.

## City transformation

[![City transformation: a composited urban scene](../media/kaggle-realvisxl-city-transformation.jpg)](https://github.com/Moorlaa/moorla-visual-tools/raw/refs/heads/main/media/kaggle-realvisxl-city-transformation.mp4)

**8.00 seconds.** Skyline and crane footage lead into a burst of composited city transformations. The excerpt preserves the transition and its original musical timing.

## Performance study

[![Performance study: an outlined figure in an outdoor scene](../media/kaggle-realvisxl-performance-study.jpg)](https://github.com/Moorlaa/moorla-visual-tools/raw/refs/heads/main/media/kaggle-realvisxl-performance-study.mp4)

**8.29 seconds.** Keyboard imagery, an isolated figure and an outdoor scene move through contour treatments and rhythmic visual transitions.

## Additional visual study

<details>
<summary>Feedback composition · 8.00 seconds</summary>

[![Feedback composition: layered monitor imagery](../media/kaggle-realvisxl-feedback-composition.jpg)](https://github.com/Moorlaa/moorla-visual-tools/raw/refs/heads/main/media/kaggle-realvisxl-feedback-composition.mp4)

Face footage, layered monitors and night exteriors form a darker, more fragmented composition. This supplementary passage documents the feedback treatment alongside the two featured excerpts.

</details>

## Source record

| Excerpt | Original file | Source timecode | Duration |
| --- | --- | --- | ---: |
| City transformation | `output_final_169-8.mp4` | `00:00:45:12` to `00:00:53:12` | 8.000 s |
| Performance study | `moorla_concert_damage_169-24.mp4` | `00:00:39:12` to `00:00:47:19` | 8.292 s |
| Feedback composition | `output_burst_feedback_smart-3.mp4` | `00:01:11:12` to `00:01:19:12` | 8.000 s |

Timecodes use `HH:MM:SS:FF` at 24 fps; the end is exclusive. The [provenance manifest](kaggle-video-provenance.json) records source and delivery hashes, exact frame ranges, output dimensions and poster timestamps. The exports were checked for complete decoding, frame count, duration and correspondence with the source passages.

These are historical outputs from the original audiovisual workflow executed with Kaggle CUDA compute, as identified by their creator. They document creative transformation and finishing; they are not execution records for the newer Kaggle pipeline or Synomorph. Exact historical checkpoint revisions and run logs are not included. Inference latency, GPU memory, generation cost and service reliability require separate measurements.

Media is shared for portfolio viewing under the [media rights notice](../RIGHTS.md). The footage, music and proprietary editing implementation are not released under an open source licence.


For a source/result comparison, see [generated planet footage before and after my proprietary img2img and finishing](https://github.com/Moorlaa/synomorph-showcase/blob/main/docs/selected-frames.md). Kaggle identifies the historical GPU hosting context, not the name of the editing algorithm.

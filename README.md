# Scene Ledger / Three Editable Timeline Studies

Three original evaluation pairs for Timeline Animation Engineering batch 024. Each project is structured JSON with ordered, named layers, timeline tracks, keyframes, and easing. The same drawing engine reads that structure for the offline browser inspector and HD render. This is not a clip embedded inside the project.

![Decoded contact sheet](Scene-Ledger-Contact-Sheet.jpg)

[Download the complete three-pair evaluation](https://github.com/SoftGhostGU/scene-ledger-timeline-samples/releases/tag/demo-v1)

| ID | Composition | Motion study | Length | Frames |
| --- | --- | --- | ---: | ---: |
| sample_042951 | Span Archive | Draw-on curves and a staged engineering plate | 14 s | 336 |
| sample_042952 | Room Tone | Three clipped color fields with overlapping blades | 36 s | 864 |
| sample_042953 | Stereo Fold | Parallel panels transform through four graphic phases | 64 s | 1536 |

**Inspect/edit:** In an extracted pair, open `project/studio.html` in Chromium and load the adjacent `timeline.json`. Scrub to any frame, pick an animated layer and property, edit a time/value/easing, and export the edited project. The original file is not overwritten. No network is needed for the inspector.

**Render:** With Node.js 22+ and FFmpeg on PATH, run `npm ci` at the dataset root, then `node render.cjs data/sample_042951/project/timeline.json Span-Archive.mp4`. The exact integer-frame project times are 0 through the last frame divided by 24. Every paired MP4 is silent, 1920×1080 and 24 fps. Run `python3 validate.py` to inspect the structure and fully decode the media.

**Rights:** All graphics, timeline design, and scenes are self-produced. The included unchanged DejaVu fonts retain their redistribution notices; @napi-rs/canvas is MIT-licensed and is installed only for rendering. No stock video, external imagery, or paid plug-ins. This three-pair ZIP is for evaluation; rights for full production data and AI training are for the agreed contract.

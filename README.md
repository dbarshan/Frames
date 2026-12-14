# Frames

**Frames** is a cross-platform desktop Non-Linear Video Editor (NLE) engineered in native C++20 for high-throughput timeline editing, multi-stage color grading, compositing, and multi-track audio mixing.

Inspired by Final Cut Pro and DaVinci Resolve, Frames decouples non-destructive project state from real-time media decoding and GPU/SIMD image processing to deliver responsive timeline scrubbing, real-time viewport playback, and deterministic offline export.

> **Status:** Architecture & Design phase. See the [High-Level Design (HLD)](./docs/hld.md) for the full technical specification.

---

## Key Features

### Timeline & Non-Destructive Editing
- **Multi-Track Timeline:** Unlimited stacked video (`V1..Vn`), audio (`A1..An`), title/overlay, and subtitle (`S1..Sn`) tracks with ripple, roll, slip, and slide edit modes.
- **Core Edit Operations:** Non-destructive add, trim, split (razor), cut, copy, paste, delete, and ripple-delete operating on rational timecodes without mutating source media.
- **Linked A/V Sync:** Automatic grouping of video clips with embedded audio tracks so edits propagate synchronously unless explicitly unlinked.
- **Undo/Redo History:** Command-pattern state history (`QUndoStack`) supporting multi-step undo/redo and edit grouping.

### Color Grading & Visual Processing
- **Two-Stage 32-bit Float Color Pipeline (`CV_32FC3`):**
  - **Primary Color Correction:** White balance (temperature/tint), exposure (EV gain), pivot contrast, and shot matching.
  - **Creative Color Grading:** Lift/Gamma/Gain color wheels, RGB & Hue-Sat curves, and trilinear 3D `.cube` LUT interpolation.
- **Real-Time Video Scopes:** Live Luma Waveform, RGB Parade, and UV Vectorscope monitors.
- **Transitions & Keyframing:** Cross-dissolve, wipe, dip-to-color, and custom shader/OpenCV transitions, plus Bezier/linear keyframe interpolation for transforms and effect parameters.
- **Text, Titles & Subtitles:** Vector/rasterized title overlays with drop-shadow and transform controls, plus dedicated subtitle tracks with SRT/WebVTT import/export and safe-area positioning.

### Media Management, Persistence & Export
- **Media Ingestion & Proxies:** Asynchronous import of video, audio, and still images via FFmpeg with background proxy generation and audio waveform peak caching.
- **Project Files (`.prj`):** Lightweight serialized project format storing asset references, timeline DAG state, effect stacks, keyframe curves, and cache pointers.
- **Offline Render & Export:** Multi-threaded export engine encoding composited video and mixed PCM audio into configurable containers (`.mp4`, `.mov`, `.mkv`) and codecs (`H.264`, `HEVC`, `ProRes`) with full-resolution parity against viewport previews.

---

## Workspace Layout

The default workspace is organized into four dockable NLE regions:
- **Media Pool & Effects Browser (Top-Left):** Imported clips, proxy status badges, transitions, titles, and `.cube` LUT presets.
- **Real-Time Viewport & Scopes (Top-Center):** Hardware-accelerated playback, J-K-L shuttle & frame-step controls, safe-area guides, and toggleable scopes.
- **Context-Sensitive Inspector (Top-Right):** Transform sliders, keyframe toggles, and the two-stage color grading suite for the active selection.
- **Multi-Track Timeline (Bottom):** Interactive canvas with audio waveforms, transition handles, and magnetic snapping.

![Frames GUI Layout Wireframe](./docs/frames_ui.png)

---

## Architecture Overview

Frames uses a **layered, event-driven control plane** paired with a **pull-based multi-threaded media pipeline** across five decoupled layers:

1. **UI Layer (Qt Widgets / QML):** Captures user input and renders panels with zero business logic or raw media buffers.
2. **Presentation & Viewport Layer:** Translates project state into view-models and uploads composited frames to the GPU via `QOpenGLWidget` / `QRhiWidget`.
3. **Application & Project Model Layer:** Pure C++ domain core owning the `TimelineGraph`, reversible `Command` mutations, `.prj` serialization, and `MasterClock`.
4. **Processing & Compositing Layer:** Evaluates the timeline at timestamp *t*, composites video layers bottom-to-top, runs OpenCV color/filter stacks, rasterizes titles/subtitles, and mixes multi-track PCM audio.
5. **Media & I/O Layer:** Wraps FFmpeg for asynchronous demuxing, random-access keyframe seeking, LRU frame caching, proxy generation, and final encoding/muxing.

![Frames High-Level System Architecture](./docs/frames_architecture.png)

### Architectural Targets
- **60 Hz UI Responsiveness:** Main GUI thread stays under 16 ms frame time; disk I/O, decoding, and filtering are strictly offloaded to worker threads.
- **Zero-Copy Media Bridge:** Shared-ownership `VideoFrame` (`std::shared_ptr<AVFrame>` + `cv::Mat` header view) with direct OpenGL/RHI texture upload.
- **Audio-Master A/V Sync:** Hardware audio callback drives `MasterClock` (target drift within ±15 ms).
- **Preview–Export Parity:** Both real-time playback and offline export share the same `IRenderGraph` compositor and `AudioMixer`.

---

## Technology Stack

| Domain | Technology | Key Modules / APIs |
| :--- | :--- | :--- |
| **Core Language** | C++20 | `std::shared_ptr`, `std::jthread`, `std::atomic`, `std::chrono` |
| **GUI & GPU Viewport** | Qt 6 | `QMainWindow`, `QGraphicsView`, `QOpenGLWidget` / `QRhiWidget`, `QUndoStack`, `QAudioSink` |
| **Image & Color Engine** | OpenCV 4.x | `cv::Mat` / `cv::UMat` (OpenCL), `cv::warpAffine`, `cv::addWeighted`, 32F LUT & scope kernels |
| **Media Container & Codec** | FFmpeg | `libavformat`, `libavcodec`, `libswscale`, `libswresample` |
| **Project Serialization** | JSON / Protobuf | `.prj` schema with asset UUIDs, rational timecodes (`num/den`), and effect parameter trees |

---

## Documentation

- [High-Level Design (HLD)](./docs/hld.md) — Detailed system scope, data flows, threading model, and color grading pipeline specification.

---

## License

This project is licensed under the **GNU General Public License v3.0**. See [LICENSE](./LICENSE) for details.

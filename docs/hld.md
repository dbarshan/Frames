# Frames - Video Editor
## High-Level Design (HLD)

**Document Version:** 1.0  
**Target Stack:** C++20, Qt 6 (Widgets / RHI / OpenGL), FFmpeg (`libav*`), OpenCV 4.x  
**Architecture Style:** Layered, Event-Driven Control Plane + Pull-Based Multi-Threaded Media Pipeline  

---

## 1. Executive Summary
**Frames** is a cross-platform desktop Non-Linear Video Editor (NLE) engineered in native C++ for high-throughput timeline editing, multi-stage color grading, compositing, and multi-track audio mixing. Inspired by Final Cut Pro and DaVinci Resolve, Frames decouples non-destructive project state from real-time media decoding and GPU/SIMD image processing, enabling responsive timeline scrubbing, real-time viewport playback, and deterministic offline export.

---

## 2. System Scope & Functional Requirements

### 2.1 Timeline & Non-Destructive Editing
* **Multi-Track Timeline:** Unlimited stacked video, audio, title/overlay, and subtitle tracks with ripple, roll, slip, and slide edit modes.
* **Core Edit Operations:** Non-destructive add, trim, split (razor), cut, copy, paste, delete, and ripple-delete operating on rational timecodes rather than mutating source media.
* **Linked A/V Sync:** Automatic grouping of video clips with embedded audio tracks so edits propagate synchronously unless explicitly unlinked.
* **Undo/Redo History:** Full command-pattern state history (`QUndoStack`) supporting multi-step undo/redo and edit grouping.

### 2.2 Visual Processing, Color & Overlays
* **Two-Stage Color Pipeline:** 32-bit floating-point (`CV_32FC3`) color processing split into **Primary Color Correction** (exposure, contrast, white balance, shot matching) and **Creative Color Grading** (Lift/Gamma/Gain wheels, RGB/Hue-Sat curves, and trilinear 3D `.cube` LUT interpolation), supported by real-time video scopes (Waveform, RGB Parade, Vectorscope).
* **Transitions & Keyframing:** Cross-dissolve, wipe, dip-to-color, and custom shader/OpenCV transitions between adjacent clips, plus Bezier/linear keyframe interpolation for transform (position, scale, rotation, opacity) and effect parameters.
* **Text, Titles & Subtitles:** Vector/rasterized title overlays with drop-shadow and transform controls, alongside dedicated subtitle tracks supporting SRT/WebVTT import/export and safe-area positioning.

### 2.3 Media Management, Persistence & Export
* **Media Ingestion & Proxies:** Asynchronous import of video, audio, and still images via FFmpeg, generating background low-resolution proxy media and audio waveform peak caches.
* **Project Persistence (`.prj`):** Lightweight serialized project files storing asset references, timeline DAG state, effect stacks, keyframe curves, and cache pointers.
* **Offline Render & Export:** Multi-threaded export engine encoding composited video and mixed PCM audio into configurable containers (`.mp4`, `.mov`, `.mkv`), codecs (`H.264`, `HEVC`, `ProRes`), resolutions, frame rates, and aspect ratios.

---

## 3. Non-Functional & Architectural Requirements

| Quality Attribute | Architectural Target | Enforcement Mechanism |
| :--- | :--- | :--- |
| **UI Responsiveness** | Main GUI thread frame time under 16 ms (60 Hz) during playback and scrubbing | Strict ban on disk I/O, FFmpeg decoding, or OpenCV filtering on the Qt GUI thread. |
| **Zero-Copy Media Bridge** | Minimize CPU memory copies between FFmpeg, OpenCV, and Qt GPU viewport | Shared ownership `VideoFrame` wrapper (`std::shared_ptr<AVFrame>` + `cv::Mat` header view) and direct OpenGL/RHI texture upload. |
| **A/V Synchronization** | Audio-master clock drift within $\pm 15\text{ ms}$ | Hardware audio callback drives `MasterClock`; video scheduler drops or repeats frames to stay locked. |
| **Preview-Export Parity** | Identical visual/audio output between viewport preview and exported file | Both subsystems invoke the same `IRenderGraph` compositor and `AudioMixer` classes. |
| **Extensibility** | Plug-in style addition of new OpenCV filters, transitions, and codecs | Abstract `IEffectNode` and `ITransitionNode` interfaces registered via an Effect Factory. |

---

## 4. Layered System Architecture
Frames is structured into **five decoupled layers** separated by strict interface contracts:

![Frames High-Level System Architecture](./frames_architecture.png)

### Layer Responsibilities
1. **UI Layer (Qt Widgets / QML):** Captures user input (shortcuts, drag-and-drop, timeline scrubbing, color wheel drags) and renders panels. Holds zero business logic or raw media buffers.
2. **Presentation & Viewport Layer:** Translates project model state into visual view-models (track geometries, waveform paths) and renders composited video frames to screen via `QOpenGLWidget` / `QRhiWidget` shaders.
3. **Application & Project Model Layer:** Pure C++ domain core. Owns the `TimelineGraph` (tracks, clips, transitions, keyframe curves), executes reversible `Command` mutations, manages `.prj` serialization (JSON/Protobuf), and coordinates the `MasterClock`.
4. **Processing & Compositing Layer:** Evaluates the timeline at a given timestamp $t$. Composites active video layers bottom-to-top, executes OpenCV color grading/filters and text/subtitle rasterization, and mixes multi-track audio PCM buffers.
5. **Media & I/O Layer:** Wraps FFmpeg (`libavformat`, `libavcodec`, `libswscale`, `libswresample`) for asynchronous demuxing, random-access keyframe seeking, LRU frame caching, background proxy generation, and final encoding/muxing.

---

## 5. Core Subsystems & Data Flows

### 5.1 Editing & State Mutation Flow (Command-Driven)
1. User performs an edit (e.g., splits a clip at `00:01:14:08` or adjusts Lift/Gamma/Gain).
2. **UI Layer** instantiates a `SplitClipCommand` or `UpdateEffectParamCommand` and pushes it to `UndoCommandEngine`.
3. `Command::execute()` mutates the `TimelineGraph` and broadcasts an `InvalidatedRangeEvent(t_start, t_end)`.
4. `FrameCache` evicts cached composite frames within `[t_start, t_end]`, and `PlaybackTransportCtrl` triggers a single-frame re-evaluation at the current playhead.

### 5.2 Real-Time Playback Pipeline (Audio-Master Pull Model)
1. **Audio Output Thread (Real-Time Priority):** OS audio device (`QAudioSink`) pulls mixed PCM chunks from `AudioMixer` and advances `MasterClock`.
2. **Video Scheduler Thread:** Reads `MasterClock::now()`, calculates the target video Presentation Timestamp (`target_pts`), and requests a composited frame from `FrameCompositor`.
3. **FrameCompositor (Worker Pool):**
   * Queries `TimelineGraph` for all active clips, transitions, titles, and subtitles intersecting `target_pts`.
   * Requests source frames from `FrameCache` (using proxy resolution during scrubbing/playback if enabled).
   * On cache miss, `DecoderPool` seeks (`av_seek_frame`) to the nearest preceding I-frame, decodes forward to `target_pts`, and stores the `VideoFrame` in `FrameCache`.
   * Converts `AVFrame` to `cv::Mat` (`CV_32FC3` for color grading), executes the clip's `EffectStack` ($\text{Color Correction} \rightarrow \text{3D LUT} \rightarrow \text{Transform}$), blends layers, overlays rasterized titles/subtitles, and computes scope histograms.
4. **Viewport Upload:** `FrameCompositor` pushes the finished frame buffer to `ViewportRenderer`, updating the GPU texture on the next vsync tick.

### 5.3 Offline Export Pipeline
1. `ExportController` takes an immutable snapshot of `ProjectDocument` (allowing safe background export).
2. Iterates sequentially from $t = 0$ to $t = \text{timeline\_duration}$ at the target export frame rate ($1 / \text{fps}$), forcing full-resolution source decoding (bypassing proxies).
3. Feeds composited `VideoFrame` objects into `avcodec_send_frame()` and mixed `AudioBuffer` chunks into the audio encoder, interleaving packets via `av_interleaved_write_frame()`.

---

## 6. Technology Stack & Library Mapping

| Domain | Technology | Specific APIs / Modules Used |
| :--- | :--- | :--- |
| **Core Language** | C++20 | `std::shared_ptr`, `std::jthread`, `std::atomic`, `std::chrono` rational time math |
| **GUI & GPU Viewport** | Qt 6 | `QMainWindow`, `QGraphicsView` (Timeline), `QOpenGLWidget` / `QRhiWidget`, `QUndoStack`, `QAudioSink` |
| **Image & Color Engine** | OpenCV 4.x | `cv::Mat` / `cv::UMat` (OpenCL), `cv::warpAffine` (transforms), `cv::addWeighted` (blending), custom 32F LUT & scope kernels |
| **Media Container & Codec** | FFmpeg | `libavformat` (demux/mux), `libavcodec` (decode/encode), `libswscale` (pixel format conversion), `libswresample` (audio resampling) |
| **Project Serialization** | JSON / Protobuf | Human-readable `.prj` schema with asset UUIDs, rational timecodes (`num/den`), and effect parameter trees |

---

## 7. Graphical User Interface (GUI) Layout & Workspace
The default workspace follows standard NLE ergonomics across four primary dockable regions:

![Frames GUI Layout Wireframe](./frames_ui.png)

* **Media Pool & Effects Browser (Top-Left):** Manages imported clips, proxy status badges, transitions, titles, and `.cube` LUT presets.
* **Real-Time Viewport & Scopes (Top-Center):** Displays hardware-accelerated playback, transport controls (J-K-L shuttle, frame step), safe-area guides, and toggleable Waveform/Parade/Vectorscope monitors.
* **Context-Sensitive Inspector (Top-Right):** Dynamically binds to the currently selected timeline clip, transition, title, or subtitle to expose transform sliders, keyframe toggles, and the two-stage color grading suite.
* **Multi-Track Timeline (Bottom):** Interactive canvas displaying stacked video (`V1..Vn`), audio (`A1..An`), and subtitle (`S1..Sn`) tracks with audio waveforms, transition handles, and magnetic snapping.

---

## 8. Appendix A: Color Grading Pipeline Architecture
Color processing in Frames is executed per frame in linear/32-bit float precision (`CV_32FC3`) to prevent banding across cascading adjustments:

1. **Stage 1 — Primary Color Correction (Normalization):**
   * **White Balance:** Temperature and tint multipliers applied per RGB channel to neutralize color casts.
   * **Exposure & Contrast:** Gain scaling ($\text{pixel} \times 2^{\text{EV}}$) and pivot contrast curve around middle gray ($0.18$ linear / $0.5$ log).
   * **Shot Matching:** Histogram/luminance range alignment between adjacent reference and target clips.
2. **Stage 2 — Creative Color Grading (Look Styling):**
   * **Color Wheels (Lift / Gamma / Gain):** Offset, power, and slope adjustments targeting shadows, midtones, and highlights independently.
   * **Tone & Hue Curves:** Spline-interpolated 1D LUTs for RGB channels and Hue-vs-Saturation / Hue-vs-Luminance adjustments.
   * **3D LUT Engine:** Parses industry-standard `.cube` files (e.g., $33 \times 33 \times 33$ or $65 \times 65 \times 65$ lattice) and applies trilinear interpolation for Log-to-Rec.709 conversion and creative film looks.
3. **Diagnostic Scopes:** Downsamples the post-grade `cv::Mat` to compute real-time **Luma Waveform**, **RGB Parade**, and **UV Vectorscope** plots in the UI.
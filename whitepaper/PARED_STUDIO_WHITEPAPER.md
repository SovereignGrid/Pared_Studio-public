<p align="center">
  <img src="../assets/brand/pared_studio_wordmark.png" alt="Pared Studio — Obsidian & Neon Pear Wordmark" width="420" />
</p>

# Pared Studio v1.0.0 — Technical Architecture, Signal Processing & Verification Whitepaper

**Document Version:** `1.0.0` · **Release Date:** December 2026 · **Publisher:** Sovereign Grid  
**Target Platform:** Windows 10 / Windows 11 (64-bit Desktop) · **Runtime Stack:** Python 3.12 · PySide6 6.8.3 · `faster-whisper` / CTranslate2 `int8` · Standalone FFmpeg 9.1  
**Locked Binary Provenance:** `ParedStudio-Setup-v1.0.0-win64.exe` (`110,649,258` bytes / `105.52 MB`)  
**SHA-256 Checksum:** `d42dcf30c808f7bd8dfac435516555013681acaf707752fa40c69411b1de42e8`

---

## Abstract

Cloud-based video rough-cut platforms impose three structural penalties on professional talking-head editors: multi-gigabyte raw media upload latency, forced custody transfer of unreleased or NDA-protected recordings to remote inference servers, and recurring SaaS compute metering coupled with lossy timeline re-encoding. **Pared Studio v1.0.0** eliminates all three constraints through a deterministic, 100% local-first Windows desktop architecture that executes media probing, WAV extraction, quantized neural speech transcription, acoustic silence gating, fuzzy bad-take pruning, transcript-anchored timeline marking, real-time gap-skipping preview, and frame-exact Non-Linear Editor (NLE) XML assembly directly on the creator's workstation.

This whitepaper documents the system architecture and verified performance of Pared Studio v1.0.0: (1) its zero-telemetry local execution model and symlink-free Windows storage design; (2) disfluency-preserving `faster-whisper` inference with Silero VAD hallucination cross-checking and crash-isolated NVIDIA CUDA/cuDNN subprocess probing; (3) the multi-pass dead-air, filler, and bad-take analysis pipeline featuring contextual rhetorical emphasis guards and noise-floor-adaptive acoustic boundary hardening; (4) exact rational frame-rate timeline arithmetic across DaVinci Resolve FCPXML v1.10, Adobe Premiere Pro FCP7 XML v4, and a balanced binary-decision-tree FFmpeg preview renderer achieving `0.000ms` to `-0.008ms` cumulative audio/video drift over 30+ minute 4K timelines; (5) verified long-form 4K stress benchmarks; and (6) zero-server Polar.sh licensing protected by hardware-bound authenticated caching and monotonic clock-rollback detection.

---

## Table of Contents

1. [Executive Summary & Design Principles](#1-executive-summary--design-principles)
2. [100% Offline Local-First Architecture & Privacy Guarantees](#2-100-offline-local-first-architecture--privacy-guarantees)
3. [Local AI Speech Engine: Disfluency Retention & CUDA Subprocess Safety](#3-local-ai-speech-engine-disfluency-retention--cuda-subprocess-safety)
4. [Multi-Pass Cut Detection & Acoustic Boundary Hardening](#4-multi-pass-cut-detection--acoustic-boundary-hardening)
5. [Exact Rational Timeline Math, NLE XML & `O(log K)` FFmpeg Scaling](#5-exact-rational-timeline-math-nle-xml--olog-k-ffmpeg-scaling)
6. [Verified Phase 5C Hardware Benchmarks & Long-Form 4K Telemetry](#6-verified-phase-5c-hardware-benchmarks--long-form-4k-telemetry)
7. [Zero-Server Licensing & Offline Cryptographic Resilience](#7-zero-server-licensing--offline-cryptographic-resilience)
8. [Packaging Compliance, Binary Lock Verification & Roadmap](#8-packaging-compliance-binary-lock-verification--roadmap)

---

## 1. Executive Summary & Design Principles

Pared Studio v1.0.0 is purpose-built for single-track talking-head footage—YouTube tutorials, developer walkthroughs, founder updates, educational courses, and podcast monologues—where manual rough-cutting consumes the majority of post-production time before creative grading, motion graphics, or B-roll layering even begin.

Rather than forcing creators into an opaque browser editor or baking destructive transcodes into every edit iteration, Pared Studio enforces five foundational invariants:

1. **Zero Cloud Media Ingestion:** Original video files, extracted audio buffers, Whisper transcripts, cut plans, and exported timelines never leave the user's Windows PC.
2. **Non-Destructive NLE-Native Sidecars:** Primary outputs are kilobyte-scale DaVinci Resolve `.fcpxml` (`~3 KB`) and Adobe Premiere Pro `.xml` (`~40 KB`) timeline files linking directly back to unaltered source camera media via RFC 8089 `file:///C:/...` URIs, alongside an optional standalone H.264/AAC `.mp4` rough cut.
3. **Exact Rational Frame Arithmetic:** Every timestamp, cut interval, and timeline marker is computed using exact rational fractions and integer video frame indices—eliminating floating-point drift across `23.976`, `29.97` Drop-Frame/Non-Drop-Frame, `30`, `59.94`, and `60 fps` timelines.
4. **Lightweight Out-of-the-Box Distribution:** By defaulting to CTranslate2 CPU `int8` inference and downloading Whisper model weights on first launch without symlinks, the standalone Windows installer weighs **`105.52 MB`** (`110,649,258` bytes) and runs on standard Windows 10/11 CPUs with zero GPU driver prerequisites.
5. **Reversible Human-in-the-Loop Control:** Every automated decision is serialized inside an interactive session plan preserving non-destructive user Keep/Cut overrides, full `Ctrl+Z` / `Ctrl+Y` undo history, and instant audio-driven `Skip Cuts: ON` rough-cut playback.

![Pared Studio v1.0.0 Hero 3-Zone Studio Workspace](../assets/03_hero_active_rough_cut.png)
*Figure 1: Pared Studio v1.0.0 3-zone Obsidian, Champagne & Neon Pear workspace analyzing a 1080p talking-head recording (`00:40 → 00:29` rough cut across 3 silences, 2 fillers, 1 merged bad take, and 4 timeline markers) with synchronized script strikethroughs, interactive waveform cut blocks, and real-time `Skip Cuts: ON` preview.*

---

## 2. 100% Offline Local-First Architecture & Privacy Guarantees

### 2.1 End-to-End Pipeline Topology

All internal stages communicate through a single deterministic, JSON-serializable cut-plan data model. Background analysis and export execute asynchronously on worker threads—never blocking the UI event loop—while external standalone `ffmpeg.exe` and `ffprobe.exe` binaries execute in hidden-window child processes under centralized lifecycle tracking for clean termination on cancellation or application exit.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                        LOCAL WORKSTATION (WINDOWS 10/11)                     │
│                                                                              │
│  [1] Source Video (.mp4/.mov/.mkv/.avi/.webm)                                │
│       │                                                                      │
│       ├──► Media Inspection Stage (standalone ffprobe)                       │
│       │      └─► Rational FPS, VFR check, Camera Timecode, 9:16 Rotation     │
│       │                                                                      │
│       └──► Audio Extraction Stage (16 kHz mono PCM WAV via ffmpeg)           │
│              │                                                               │
│              ├──► Local Speech Transcription Engine                          │
│              │      ├─ Isolated Child-Process CUDA / cuDNN Safety Probe      │
│              │      ├─ faster-whisper (int8 / int8_float16) + Tuned VAD      │
│              │      ├─ Multi-Signal Hallucination Rejection                  │
│              │      └─ Noise-Floor-Adaptive Acoustic Boundary Refinement     │
│              │                                                               │
│              └──► Vectorized RMS Dead-Air Silence Gating                     │
│                     │                                                        │
│                     ▼                                                        │
│              Disfluency, Bad-Take & Marker Analyzer                          │
│                ├─ Clause Segmentation & Mid-Sentence Restart Splitting       │
│                ├─ Context-Aware Multi-Tier Filler Filtering                  │
│                ├─ Fuzzy Retake Detection + Rhetorical Emphasis Protection    │
│                └─ Steel Blue [B-Roll] & Warm Amber [Review] Cue Extraction   │
│                     │                                                        │
│                     ▼                                                        │
│              Priority Timeline Merger & Frame Grid Snapper                   │
│                ├─ Priority Overlap Resolution (Bad Take > Filler > Silence)  │
│                ├─ Cut-Adjacent Micro-Sliver Prevention                       │
│                └─ Frame-Exact Serializable Session Plan + Auto-Save          │
│                     │                                                        │
│       ┌─────────────┴─────────────────────────┐                              │
│       ▼                                       ▼                              │
│  Interactive 3-Zone Studio UI         NLE & MP4 Export Subsystem             │
│   ├─ Video Monitor (WAV-synced)        ├─ DaVinci Resolve (.fcpxml v1.10)    │
│   ├─ Script Editor (Fast Tab Pool)     ├─ Premiere Pro FCP7 XML (v4)         │
│   └─ Interactive Waveform Timeline     └─ Cleaned MP4 (O(log K) BST Pipeline)│
└──────────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Zero-Telemetry & Minimal Network Audit Surface

Pared Studio embeds **zero** analytics SDKs, crash-reporting beacons, usage telemetry collectors, or Sovereign Grid licensing relay servers. During normal video editing, transcription, script review, preview playback, and NLE export, outbound network traffic is strictly **zero bytes**. Outbound HTTPS requests occur exclusively during two explicit user-initiated or subscription-lifecycle operations:

1. **User-Confirmed Local Model Download:** Fetches CTranslate2 weights once directly into `%LOCALAPPDATA%\ParedStudio\models\<model>\` with **zero Windows symlinks** (eliminating Windows Developer Mode or administrator privilege requirements).
2. **Direct Polar.sh Public License Verification:** Communicates solely with Polar.sh's public Customer Portal endpoints (`https://api.polar.sh/v1/customer-portal/license-keys/{activate,validate,deactivate}`), transmitting only the key string, public Organization ID, and non-identifying device label—never media filenames, file paths, audio, or transcript text.

### 2.3 Per-User Storage & Frozen Windowed Download Resilience

All runtime state is cleanly isolated inside `%LOCALAPPDATA%\ParedStudio\`:

| Directory | Contents | Engineering Role |
| :--- | :--- | :--- |
| `models\` | Model weights, tokenizer & vocabulary files | Symlink-free local `faster-whisper` weights with post-download integrity checks |
| `session\` | Extracted `16 kHz` WAV cache & auto-save session JSON | Powers stutter-free WAV-driven rough-cut preview and crash-safe edit recovery |
| `license\` | Authenticated local license cache | Hardware-bound entitlement persistence for Pro Monthly offline grace & Pro Lifetime |
| `logs\` | Rotating UTF-8 diagnostic logs (`5 MiB × 5`) | Local troubleshooting accessed via `⚙ Settings → Open Logs Folder` |
| `settings.json` | User UI preferences | Remembers last Export format, Strictness preset, Smart Cuts, and preferred AI model |

On Windows GUI builds compiled without an attached console stream, third-party download progress wrappers that assume an active standard-error terminal stream can stall or throw exceptions inside background worker threads. Pared Studio v1.0.0 avoids that failure mode with safe stdio initialization prior to Qt startup and a dedicated HTTPS chunked streaming downloader featuring live MB/s telemetry, automatic retry recovery, free-disk preflight checks, and immediate socket-teardown cancellation when the user clicks **Cancel Download** or closes the dialog.

![First-Run Symlink-Free Whisper Model Downloader](../assets/10_first_run_model_download.png)
*Figure 2: First-run `small.en` streaming model downloader writing directly to `%LOCALAPPDATA%\ParedStudio\models\small.en` with zero Windows symlinks, live free-disk verification (`290.1 GB free`), real MB/s telemetry, and instant cancellation.*

---

## 3. Local AI Speech Engine: Disfluency Retention & CUDA Subprocess Safety

### 3.1 Why Standard ASR Pipelines Break Rough-Cut Editors

Off-the-shelf speech-to-text pipelines optimize for clean readability rather than rough-cut precision. In particular:

- **Disfluency Suppression:** Standard Whisper decoding—and especially distilled checkpoints—silently normalizes away `"um"`, `"uh"`, `"er"`, and brief false starts, leaving creators unable to detect or cut vocal hesitations.
- **Dead-Air Hallucination Loops:** Multi-second silent pauses cause context-conditioned autoregressive decoders to emit phantom phrases (*"Thank you for watching"*, *"Subscribe"*, or looping repetitions) spanning silent frames.
- **Container Decoder Fragility:** Passing media paths directly through third-party container wrappers can trigger cross-version demuxer errors on Windows desktop distributions.

Pared Studio addresses all three issues within its local transcription engine:

1. **Disfluency-Preserving Prompting & Curated Non-Distilled Catalog:** Transcription runs with independent-window decoding, word-level timing extraction, and a curated disfluency-primed prompt so hesitation tokens survive intact. Distilled checkpoints that strip fillers are deliberately excluded from the 8-model UI catalog (`tiny.en`, `base.en`, `small.en` default CPU, `medium.en`, `large-v3-turbo`, `large-v3`, `small`, `medium`).
2. **Direct In-Memory PCM Decoding:** Speech inference reads the extracted `16 kHz` mono PCM WAV directly into memory-normalized floating-point arrays, bypassing unstable external demuxer bindings.
3. **Disfluency-Safe VAD & Multi-Signal Hallucination Rejection:** Silero VAD sensitivity is calibrated specifically not to drop brief hesitation utterances (`80–250 ms`), while every decoded segment passes through a four-stage hallucination filter combining:
   - **Direct Acoustic Energy Cross-Checking:** Compares segment timestamps against raw WAV RMS energy so phantom text emitted over true silence is discarded immediately.
   - **Dual Decoder Confidence Gating:** Rejects low-confidence speech segments using paired no-speech probability and log-probability thresholds.
   - **Compression-Ratio Loop Guard:** Catches repetitive text loops across silent spans.
   - **Boilerplate Phantom Filtering:** Drops common subtitle artifacts (*"thank you for watching"*, *"please subscribe"*, etc.) when confidence signals are weak.

![Pared Studio 8-Model AI Selector](../assets/05_ai_model_dropdown.png)
*Figure 3: Three-tone local `faster-whisper` model selector exposing 8 curated non-distilled models (`tiny.en` through `large-v3` and multilingual checkpoints) with live local readiness pills.*

### 3.2 Crash-Proof Isolated Subprocess NVIDIA CUDA / cuDNN Probing

On Windows workstations, probing GPU inference directly inside the main desktop process carries severe stability risk: driver APIs can report a capable NVIDIA GPU even when required CUDA 12 or cuDNN 9 runtime DLLs are missing or mismatched—triggering native C++ abort terminations that bypass application exception handlers and close the GUI abruptly.

Before loading any Whisper model in-process, Pared Studio runs a sandboxed child-process hardware verification probe (`CREATE_NO_WINDOW`) that executes four safety checks prior to Qt UI initialization:

1. Discovers bundled and system NVIDIA CUDA/cuDNN library search paths.
2. Queries available CUDA compute devices and supported quantized tensor types.
3. Verifies dynamic loading of required CUDA 12 / cuDNN 9 runtime libraries.
4. Executes a live host → GPU device → host tensor memory round-trip inside the isolated child process.

If every check passes, Pared Studio unlocks VRAM-tiered GPU acceleration (`small.en`, `medium.en`, or `large-v3-turbo`). If any library is absent or the round-trip fails, the main studio logs the diagnostic fallback reason cleanly and runs seamlessly in **`CPU Mode (int8)`** with zero crashes.

![Offline Privacy and Automatic Hardware Detection Badges](../assets/11_hardware_badges_offline.png)
*Figure 4: Live header badges comparing default zero-dependency `CPU Mode (int8)` fallback against automatic `GPU Accelerated` detection after passing the isolated CUDA/cuDNN subprocess round-trip.*

---

## 4. Multi-Pass Cut Detection & Acoustic Boundary Hardening

### 4.1 Pass A: Vectorized RMS Dead-Air Silence Detection

Dead-air silence detection operates directly on the normalized `16 kHz` mono WAV buffer using vectorized prefix-sum energy integration across overlapping millisecond windows—yielding linear `O(N)` throughput (`~0.32–0.34 s` across a 30+ minute video). Brief interior mouth-click spikes are filtered so transient noise does not fracture genuine silences, while user-selectable presets protect natural `0.25s–0.55s` conversational breathing room:

| Strictness Preset | RMS Threshold | Min Pause Duration | Pre / Post Speech Padding | Filler Tier Depth | Bad-Take Pruning Posture |
| :--- | :---: | :---: | :---: | :--- | :--- |
| **`Gentle`** *(Conservative)* | `-42.0 dBFS` | `1.50 s` | `150 ms` (`Roomy`) | Tier 1 only (`um`, `uh`, `er`, `ah`, `hmm`) | Conservative high-similarity retake match |
| **`Balanced`** *(Default)* | `-38.0 dBFS` | `1.15 s` | `120 ms` (`Natural`) | Tiers 1 + 2 (`you know`, `i mean`, contextual `like`) | Balanced creator false-start pruning |
| **`Aggressive`** | `-35.0 dBFS` | `0.55 s` | `80 ms` (`Tight`) | Tiers 1 + 2 + 3 (`basically`, `literally`, `actually`, `sort of`, `kind of`, `so yeah`) | Tight fast-paced Shorts / Reels pacing |

Creators can independently adjust **Silence Cut** (`Low` / `Med` / `High`) and **Padding** (`Tight` / `Natural` / `Roomy`), toggle individual **Smart Cuts** chips (`Silences`, `Fillers`, `Bad Takes`, `Markers`), or expand the collapsible **Fine-Tune (`dB / ms`)** drawer (`-60` to `-20 dBFS`, `0.25–3.00 s`, `0–300 ms`).

![Controls Card and Fine-Tune Drawer Expanded](../assets/06_controls_finetune_drawer.png)
*Figure 5: Studio Controls card displaying `Balanced` Strictness, individual `Smart Cuts` toggles, `Silence Cut` / `Padding` feel pills, and the expanded `Fine-Tune (dB / ms)` drawer.*

### 4.2 Pass B & C: Contextual Fillers & Fuzzy Repeated Bad-Take Engine

Speech word tokens are segmented into conversational clauses using calibrated pause thresholds, punctuation cues, and mid-sentence restart detection (splitting aborted clauses when a speaker resets mid-breath or inserts explicit self-correction cues such as *"wait"*, *"sorry"*, or *"um"*).

1. **Context-Aware Filler Disambiguation:** Pure vocal hesitations (`um`, `uh`, `er`, `ah`, `hmm`) are flagged directly, while discourse crutches such as `"like"` undergo lexical neighborhood analysis—preserving legitimate phrases (*"looks like"*, *"feel like"*, *"like this"*, *"like that"*) while catching isolated hesitation uses surrounded by pauses or fillers.
2. **Multi-Signal Bad-Take Scoring:** Within a bounded forward lookahead window, consecutive utterances are evaluated across edit-distance similarity, token-set overlap, content-word overlap, ordered subsequence coverage, leading false-start prefixes, incomplete trailing clause structures, and spoken reset phrases (*"let me start over"*, *"take two"*, *"scratch that"*). Superseded aborted attempts are struck through as **Bad Take**, keeping the creator's clean final delivery intact.
3. **Four Rhetorical Emphasis Guards:** Deliberate pacing and stylistic repetition are protected from false-positive removal through four structural checks:
   - *Anaphoric Rhythmic Parallelism:* Shared opening stems leading into distinct punchlines (*"No subscriptions. No cloud uploads."*).
   - *Contrastive Antithesis:* Paired negation-and-affirmation contrasts (*"You don't need X. You need Y."*).
   - *Reinforcing Intensifier Follow-Up:* Complete assertions followed by emphatic intensifiers (*"It works. Seriously, it works."*).
   - *Punchy Shorter Echo / Callback:* Complete statements underscored by brief deliberate callbacks (*"Never trust auto exposure. Never."*).

### 4.3 Pass D: Spoken `[B-Roll]` & `[Review]` Timeline Markers

Kept speech segments are scanned for structural editorial cues and snapped strictly to kept video frames:
- **Steel Blue `[B-Roll]` Markers:** Triggered by sequential/topic transitions (*"first step"*, *"moving on"*, *"next up"*, *"to wrap up"*) and visual callouts (*"for example"*, *"take a look at"*, *"on screen"*), surfaced inside both the **`Markers`** script filter tab and NLE timeline marker tracks.
- **Warm Amber `[Review]` (Verify) Markers:** Triggered by spoken self-correction/hedging phrases (*"double check"*, *"fix in post"*, *"not sure if"*), low local transcription confidence spans, or borderline retake similarity scores flagged for quick human verification.

### 4.4 Acoustic Boundary Hardening & Cut-Adjacent Merger

Stress-testing real human and synthetic talking-head footage resolved two subtle rough-cut edge artifacts in v1.0.0:

1. **Noise-Floor-Adaptive Onset/Offset & Hesitation Disambiguation:** Standard ASR dynamic time warping can lag behind soft plosive/fricative consonant attacks (*"First,"*, *"Moving"*), clip quiet trailing syllables before pauses, or collapse drawn-out hesitations alongside neighboring kept words. Pared Studio runs multi-pass acoustic boundary refinement using each clip's measured background noise floor to capture clean consonant attacks, isolate extended hesitation vowel tails without leaking leftover `"uh"`/`"um"` sounds, and separate collapsed adjacent word tokens—clamped strictly against neighboring kept speech so no neighboring syllable is ever clipped.
2. **Symmetric Cut-Adjacent Padding Suppression:** Overlapping candidate cuts merge under strict priority (**Bad Take > Filler > Silence**), coalescing closely spaced retakes with brief natural pre-roll before clean speech. Where a silence cut directly touches an adjacent filler or bad-take cut with zero kept speech between them, edge padding is suppressed symmetrically across the boundary—eliminating **100%** of multi-frame orphan flash-frame slivers while preserving independent per-region Keep/Cut toggles in the UI.

![Active Skip Cuts Preview and Markers](../assets/04_skip_cuts_preview_active.png)
*Figure 6: `Skip Cuts: ON` rough-cut preview jumped cleanly past the discarded bad take to `00:00:18.00`, displaying inline Blue `[B-Roll]` pills, `"uh,"` filler strikethrough, Warm Amber `[Review]` verification marker, and the full-width interactive waveform timeline.*

---

## 5. Exact Rational Timeline Math, NLE XML & `O(log K)` FFmpeg Scaling

### 5.1 Exact Rational Frame Grid & Media Authority

Representing NTSC fractional frame rates such as `23.976 fps` (`24000/1001`) or `29.97 fps` (`30000/1001`) as IEEE-754 floating-point numbers accumulates millisecond drift across hundreds of splices. Pared Studio performs all timeline math exclusively with exact rational fractions (`fractions.Fraction`) and integer frame indices:

- **Authoritative Timeline Duration:** Duration is derived strictly from exact video frame counts (`total_frames / fps`) rather than padded audio-stream lengths.
- **Variable Frame Rate (VFR) Detection:** Automatically alerts editors with a non-blocking banner whenever declared and average frame rates diverge beyond broadcast tolerances or container timebases indicate VFR phone/screen captures.
- **9:16 Display Rotation & SMPTE DF/NDF Timecode:** Normalizes Display Matrix orientation metadata into upright `display_width × display_height` (`1080×1920`, `2160×3840`), preserves camera start timecodes (`01:00:00:00` NDF / `01:00:00;00` DF), and implements exact SMPTE Drop-Frame cadence arithmetic (`29.97` / `59.94 fps`).
- **RFC 8089 Windows Media URIs:** Properly percent-encodes spaces, `#`, `%`, `&`, parentheses, and Unicode paths while preserving Windows drive letters (`file:///C:/...`) and UNC network paths (`file://server/share/...`) for reliable automatic relinking in DaVinci Resolve and Premiere Pro.

### 5.2 NLE Formats: DaVinci Resolve FCPXML v1.10 & Premiere Pro FCP7 XML v4

- **DaVinci Resolve (`.fcpxml`):** Emits DTD-valid FCPXML v1.10 (or v1.9) with lowest-terms rational durations, upright portrait/landscape dimensions, exact `DF`/`NDF` timecode attributes, preserved source start timecodes, and frame-snapped `<marker>` elements (`[B-Roll]` standard markers; `[Review]` `completed="0"` To-Do verification markers).
- **Adobe Premiere Pro (`.xml`):** Emits FCP7 `xmeml` v4 (or v5) referencing a single master media `<file>` entry (preventing duplicate Media Bin clips), synchronized `<timebase>` + `<ntsc>` blocks across sequence and clip items (eliminating Premiere tick drift), reciprocal linked `V1` + `A1`/`A2` tracks, and dual color-coded Blue/Yellow sequence markers.

![NLE Export Format Selector and In-App Guide](../assets/17_export_format_selector.png)
*Figure 7: One-click Export Card format selector (`DaVinci Resolve (.fcpxml)`, `Premiere Pro (.xml)`, `Cleaned MP4 (.mp4)`) enforcing Free Trial caps and validation guards consistently across all targets.*

![File Explorer Proof of Non-Destructive NLE and MP4 Outputs](../assets/19_explorer_pared_exports.png)
*Figure 8: Verified Windows File Explorer output (`pared_demo_cut.fcpxml` `3 KB`, `pared_demo_cut.xml` `40 KB`, `pared_demo_cut.mp4` `8,360 KB`) generated from a single local analysis pass.*

### 5.3 `O(log K)` Balanced Binary Decision Tree FFmpeg & Sample-Accurate WAV Assembly

Exporting long-form 4K rough cuts with 300–550+ splices via naive FFmpeg `split` + `trim` + `concat` filtergraphs allocates `K` concurrent frame buffers—causing `O(N_frames × K)` RAM spikes and cumulative AAC drift (`-18.84 ms` across 311 cuts). For multi-cut timelines, Pared Studio switches automatically to a two-stream constant-memory architecture:

1. **Balanced Binary-Search-Tree Video Frame Selection:** Sorts kept clip frame intervals into a balanced binary decision tree evaluated per frame inside a single linear FFmpeg filter chain. Each frame requires at most `⌈log2(K)⌉` integer comparisons (`<= 9` checks at `K = 431` clips) with `O(1)` video buffer memory, optional early-EOF trimming for 3-minute Free Trial previews (`2.8×` faster on 30-minute 4K media), and automatic even-dimension padding for odd-resolution screen captures.
2. **Sample-Accurate PCM Audio Assembly:** Assembles source PCM samples in-memory locked strictly to exact rational clip frame boundaries, applies smooth half-sine micro-fades across cut seams to prevent clicks/pops, normalizes sample rates (`<= 48 kHz` standard delivery) and stereo channel layout for universal NLE/web compatibility, and streams complex filter instructions via temporary filter-script files for Windows command-line safety.

### 5.4 Low-Latency 3-Zone Desktop UI & Audio-Driven Rough-Cut Preview

To eliminate 4K H.264/HEVC keyframe-seek stutter during live **`Skip Cuts: ON`** playback, the video monitor configures Qt's FFmpeg media backend and drives gap-skipping playback from the pre-extracted local WAV clock synced to decoded video frames. Simultaneously, the interactive script editor uses pooled visibility toggling (`All` / `Cuts Only` / `Markers`) and in-place region updates—building 969 interactive transcript blocks in `14.8 ms` (`~98×` faster than naive widget reconstruction).

---

## 6. Verified Phase 5C Hardware Benchmarks & Long-Form 4K Telemetry

All telemetry below was measured on local hardware using Pared Studio's reproducible 30-minute benchmark suite (archived alongside the public repository in JSON telemetry).

### 6.1 Verified Test Workstation & Runtime Configuration

| Parameter | Measured Environment |
| :--- | :--- |
| **Application Version** | `ParedStudio v1.0.0` |
| **Operating System** | `Windows-11-10.0.26300-SP0` (64-bit) |
| **CPU** | Intel(R) Core(TM) i7-10750H CPU @ 2.60 GHz (`6` physical cores / `12` logical threads) |
| **System Memory** | `15.87 GB` RAM |
| **Detected GPU / Probe Behavior** | NVIDIA GeForce GTX 1650 Ti (`4.0 GB` VRAM, Driver `617.42`) → CUDA 12/cuDNN 9 DLLs absent → safe isolated-probe fallback to **`CPU Mode (int8)`** |
| **Whisper Model / Quantization** | `small.en` (`int8`) |
| **Runtime Stack** | Python `3.12.10` · PySide6 `6.8.3` · Standalone Gyan.dev FFmpeg `9.1` |

### 6.2 Long-Form 30+ Minute 1080p & 4K Stress Matrix

| Workload | Resolution & Frame Rate | Source Length | Transcript / Cuts / Kept Clips / Markers | Audio Extract + Silence + CutPlan | FCPXML / Premiere XML | MP4 Render | Measured A/V Sync Drift | Peak RAM (Py / FFmpeg) |
| :--- | :--- | ---: | :--- | ---: | ---: | ---: | ---: | ---: |
| **30m 4K 23.976fps NDF** | `3840×2160` @ `24000/1001` (`01:00:00:00`) | `30.5 min` (`43,920 f`) | `608` segs · `544` cuts · `431` clips · `21` markers | `2.31 s` | `22.3 ms` / `95.5 ms` | `235.3 s` *(Full `24,653 f`)* | **`+0.000 ms`** (`0.0000 f`) | `59.4 MB` / `1,178.5 MB` |
| **30m 4K 29.97fps DF** | `3840×2160` @ `30000/1001` DF (`01:00:00;00`) | `30.1 min` (`54,180 f`) | `600` segs · `536` cuts · `427` clips · `22` markers | `2.29 s` | `14.0 ms` / `95.7 ms` | `52.2 s` *(3-min Cap `5,394 f`)* | **`-0.008 ms`** (`0.0002 f`) | `140.9 MB` / `1,172.3 MB` |
| **30m 1080p 60fps CFR** | `1920×1080` @ `60/1` CFR | `30.0 min` (`108,000 f`) | `600` segs · `528` cuts · `417` clips · `21` markers | `2.31 s` | `13.4 ms` / `93.0 ms` | `143.8 s` *(Full `61,612 f`)* | **`+0.000 ms`** (`0.0000 f`) | `113.1 MB` / `351.4 MB` |
| **30m 1080p VFR Source** | `1920×1080` @ `24/1` (`VFR Flagged`) | `34.2 min` (`49,248 f`) | `684` segs · `568` cuts · `451` clips · `23` markers | `2.63 s` | `14.8 ms` / `102.0 ms` | `12.0 s` *(3-min Cap `4,320 f`)* | **`+0.000 ms`** (`0.0000 f`) | `67.5 MB` / `339.7 MB` |

Across all four long-form stress tests (`2,176` total cuts evaluated), FCPXML and Premiere XML timelines verified **`0` gap frames**, `100%` integer rational alignment, and **`0` orphan FFmpeg processes**.

### 6.3 End-to-End Local AI Speech Pipeline (`faster-whisper` CPU `int8`)

| Benchmark Metric | Measured Result (`small.en` · CPU `int8`) |
| :--- | :--- |
| **Reference Stress Clip (`1920×1080`, `30000/1001 fps`)** | `68.67 s` source → `45.88 s` kept (`33.2%` trimmed · `11` clean clips, `0` orphan slivers) |
| **End-to-End Pipeline Time (Probe + Extract + Whisper + CutPlan)** | **`15.52 s`** (**`4.43×` faster than realtime** · Real-Time Factor `0.226`) |
| **Projected 30-Minute Talking-Head Analysis (CPU `int8`)** | **`~6.78 minutes`** (100% offline, zero GPU required) |
| **Export Timings (FCPXML / Premiere XML / MP4 `fast` CRF 20)** | `2.57 ms` / `5.49 ms` / `7.03 s` |
| **Exported MP4 Frame & Sync Verification** | `1,375` / `1,375` frames · **`+0.000 ms`** A/V drift |
| **Peak Python RSS (Whisper `small.en` Loaded)** | `723.2 MB` |
| **Showcase Walkthrough Reference Clip (`1920×1080`, `30/1 fps`, `40.133 s`)** | `40.133 s` → `29.167 s` (`27.3%` saved · `6` kept clips · `875` exact frames · **`+0.000 ms`** A/V drift · zero leaked fillers) |

### 6.4 Headless UI Responsiveness at 30-Minute Scale & Optimization Gains

Evaluated on the `30.5-minute` 4K workload (`608` transcript segments, `969` rendered interactive script blocks, `544` active cuts, `21` markers):

| Operation / Optimization Target | Baseline Timing | v1.0.0 Hardened Timing | Speedup / Outcome |
| :--- | ---: | ---: | :--- |
| Script Timeline Block Assembly (`O(W+R+M log B)`) | `1,108.3 ms` *(520 segs)* | **`14.84 ms`** *(608 segs / 969 blocks)* | **~75–98× faster** |
| Single-Click Cut Override Toggle | `3,050.0 ms` *(520 segs)* | **`230.51 ms`** *(full 969-block UI)* | **~13–55× faster** |
| Undo (`Ctrl+Z`) / Redo (`Ctrl+Y`) at 608-Segment Scale | `2,964.9 ms` *(520 segs)* | **`159.58 ms`** / **`208.14 ms`** | **~14–230× faster** |
| Script Tab Filter Switch (`Cuts Only` / `Markers` / `All`) | `1,774.7 ms` | **`69.10 ms`** / **`32.97 ms`** / `869.18 ms` | **~20–54× faster** |
| 180× Playhead Highlight & Scroll Updates across 30 min | — | **`119.44 ms`** total (`< 0.7 ms`/tick) | **Zero UI stutter** |
| 311-Clip 1080p MP4 Render (Balanced BST Pipeline) | `56.74 s` (`-18.84 ms` drift) | **`6.65 s`** (**`+0.004 ms`** drift) | **8.5× faster · 0.000f lock** |
| 3-Minute Trial Cap on 30m 4K DF (Early-EOF Framing) | `143.98 s` | **`52.17 s`** (`-0.008 ms` drift) | **2.8× faster** |
| Peak UI Process RSS / Teardown Warnings / Orphan FFmpeg | — | **`296.8 MB` / `0` / `0`** | **Zero leaks** |

---

## 7. Zero-Server Licensing & Offline Cryptographic Resilience

### 7.1 Zero-Secrets Polar.sh Direct Customer Portal Architecture

Pared Studio operates **zero proprietary license servers** and embeds **zero secret API tokens** inside its distributed installer or application binary (only Sovereign Grid's public Polar Organization ID, public product benefit identifiers, and public storefront/portal URLs). All activation, validation, and deactivation requests target Polar.sh's public Customer Portal License Key API directly:

- `POST https://api.polar.sh/v1/customer-portal/license-keys/activate`
- `POST https://api.polar.sh/v1/customer-portal/license-keys/validate`
- `POST https://api.polar.sh/v1/customer-portal/license-keys/deactivate`

Tier entitlements resolve strictly from Polar's returned product benefit identity rather than client-side key formatting alone—enabling seamless support for both `PARED-...` Monthly subscription keys and Polar UUID Lifetime keys (issued identically by Polar card checkout and Sovereign Grid's standalone USDT TRC-20 crypto checkout):

| Entitlement Tier | Pricing (Launch Special) | Export Limit | Offline Entitlement & Resilience | Device Seats |
| :--- | :--- | :--- | :--- | :---: |
| **Free Trial** | `$0` (no key required) | First **`180.0 s`** (`3` min) exact frame-floored export across `.fcpxml`, `.xml`, `.mp4` | 100% offline indefinitely; full analysis, script review, and `Skip Cuts: ON` preview unlocked | Unlimited |
| **Pro Monthly** | `$14.99/mo` (`~~$19.99~~`) | Unlimited | Silent startup online re-validation + **`14-day` offline grace window** with clock-rollback guard | `3` PCs |
| **Pro Lifetime** | `$129` one-time (`~~$149~~`) *(Card or USDT TRC-20)* | Unlimited | **Permanent offline activation** once activated; network outages & `5xx` errors never lock out users | `3` PCs |

### 7.2 Local Cache Integrity, Hardware Binding & Clock-Rollback Protection

Validated entitlements persist atomically inside `%LOCALAPPDATA%\ParedStudio\license\license.json` using defense-in-depth protections:

1. **Privacy-Preserving Machine Binding:** Binds cached activations to a one-way cryptographic machine digest so copied license cache files do not transfer entitlements across separate Windows workstations.
2. **Authenticated Integrity Envelope:** Signs cached entitlement payloads with a hardware-derived keyed cryptographic message authentication code verified in constant time; any manual editing or schema mismatch reverts cleanly to Free Trial.
3. **Monotonic Clock-Rollback Guard:** Tracks monotonic validation timestamps across launches. If the system clock is rolled backward beyond standard NTP drift tolerances, Pro Monthly pauses offline grace until online re-validation confirms entitlement status—while Pro Lifetime stays permanently active offline once activated.

<p align="center">
  <img src="../assets/14_license_monthly_activated.png" alt="Pro Monthly Activated State" width="47%" />
  &nbsp;&nbsp;
  <img src="../assets/15_license_lifetime_activated.png" alt="Pro Lifetime Activated State" width="47%" />
</p>

*Figure 9: License & Activation modals showing Pro Monthly (`14.0 of 14 days` offline grace, masked placeholder key) and Pro Lifetime (`Permanent offline activation`, one-click `Deactivate This PC` seat transfer).*

---

## 8. Packaging Compliance, Binary Lock Verification & Roadmap

### 8.1 Standalone FFmpeg Compliance & `--onedir` Installer Optimization

- **Strict Separate-Process FFmpeg Distribution:** Pared Studio never statically or dynamically links against FFmpeg libraries (`libavcodec`, `libavformat`, `libavutil`, `libavfilter`, `libswresample`, `libswscale`). Standalone unmodified `ffmpeg.exe` and `ffprobe.exe` (Gyan.dev FFmpeg 9.1 essentials) are invoked strictly as external child processes, accompanied inside the installed `docs\` directory by `THIRD_PARTY_LICENSES.txt` containing full LGPL/GPL notices and matching source references.
- **PyInstaller `--onedir` + Inno Setup 6 Compression:** Avoiding single-file self-extractors eliminates startup extraction delays and reduces false-positive AV heuristics. Trimming unused Qt submodules (`87%` reduction: `473.5 MB` → `62.3 MB`), shipping FFmpeg essentials, and compiling with Inno Setup 6 `128 MB` LZMA2 solid deduplication brought `ParedStudio-Setup-v1.0.0-win64.exe` down by `48.6%` (from `205.21 MB` to **`105.52 MB`** / `110,649,258` bytes; `522.98 MB` uncompressed `--onedir` payload), complete with a release code-signing hook and all six offline dark-themed user guides accessible from `⚙ Settings`.

![In-App Dark Markdown NLE Import Guide](../assets/09_help_viewer_nle_guide.png)
*Figure 10: Built-in Obsidian in-app help viewer rendering offline NLE Import & Verification checklists inside the packaged application.*

### 8.2 Locked v1.0.0 Binary Verification & Clean Windows QA Sign-Off

Prior to launch packaging, `ParedStudio-Setup-v1.0.0-win64.exe` passed end-to-end verification on a clean-slate standard Windows user profile (zero Python, Git, or system FFmpeg on `PATH`) and was cryptographically locked:

- **Clean Profile Installation & Offline Docs:** Zero missing DLLs, pixel-exact Neon Pear icon across taskbar/Start Menu/desktop, and all six bundled offline guides rendering cleanly.
- **Live Symlink-Free Model Downloads:** Verified `tiny.en` (`74.5 MB` in `11.34s`) and `small.en` downloads with `0` symlinks, `<150 ms` socket-abort cancellation, and safe dialog closure.
- **End-to-End Polar Licensing & Offline Relaunch:** Verified `Free Trial` (`180s` export cap) → `Pro Monthly` activation → `Deactivate This PC` → `Pro Lifetime` activation → `100%` Wi-Fi-off cold relaunch.
- **Locked Checksum Verification (Windows PowerShell):**
  ```powershell
  Get-FileHash .\ParedStudio-Setup-v1.0.0-win64.exe -Algorithm SHA256
  # Expected SHA256: D42DCF30C808F7BD8DFAC435516555013681ACAF707752FA40C69411B1DE42E8
  # Exact Size:      110,649,258 bytes (105.52 MB)
  ```

### 8.3 Engineering Roadmap Beyond v1.0.0

- **v1.1 Incremental Polish (Planned):** One-click `Settings → Clear Session Audio Cache` maintenance utility for pruning `%LOCALAPPDATA%\ParedStudio\session\*_16k.wav`, live real-device iPhone 9:16 Display-Matrix rotation verification during standalone MP4 previews (NLE `.fcpxml`/`.xml` outputs already preserve upright display dimensions), and tunable live-preview cut-jump ducking.
- **v2 Horizon (Explicitly Separated from v1.0.0 Scope):** Multi-camera synchronization and multi-track audio alignment, live NLE socket bridges, and optional visual scene-cut assistance.

---

*© 2026 Sovereign Grid — Pared Studio v1.0.0 · [sovereigngrid.app/products/pared-studio](https://sovereigngrid.app/products/pared-studio) · [info@sovereigngrid.app](mailto:info@sovereigngrid.app)*

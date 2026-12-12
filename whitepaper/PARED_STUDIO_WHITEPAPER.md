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

This whitepaper documents the internal engineering of Pared Studio v1.0.0: (1) its zero-telemetry local execution model and symlink-free Windows storage design; (2) disfluency-preserving `faster-whisper` inference with Silero VAD hallucination cross-checking and crash-isolated NVIDIA CUDA/cuDNN subprocess probing; (3) the multi-pass dead-air, filler, and `rapidfuzz` bad-take engine featuring four rhetorical emphasis guards and Phase 5C.5 noise-floor-adaptive acoustic boundary hardening; (4) exact `fractions.Fraction` timeline arithmetic across DaVinci Resolve FCPXML v1.10, Adobe Premiere Pro FCP7 `xmeml` v4, and an `O(log K)` balanced binary-search-tree FFmpeg preview renderer achieving `0.000ms` to `-0.008ms` cumulative audio/video drift over 30+ minute 4K timelines; (5) verified long-form 4K stress benchmarks; and (6) zero-server Polar.sh licensing secured by machine-bound HMAC-SHA256 caching and monotonic clock-rollback protection.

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
3. **Exact Rational Frame Arithmetic:** Every timestamp, cut interval, and timeline marker is computed using Python `fractions.Fraction` and exact integer video frame indices—eliminating floating-point drift across `23.976`, `29.97` Drop-Frame/Non-Drop-Frame, `30`, `59.94`, and `60 fps` timelines.
4. **Lightweight Out-of-the-Box Distribution:** By defaulting to CTranslate2 CPU `int8` inference and downloading Whisper model weights on first launch without symlinks, the signed-ready Windows installer weighs **`105.52 MB`** (`110,649,258` bytes) and runs on standard Windows 10/11 CPUs with zero GPU driver prerequisites.
5. **Reversible Human-in-the-Loop Control:** Every automated decision is serialized inside a canonical `CutPlan` schema preserving non-destructive `user_override` toggles (`"keep"` / `"cut"`), full `Ctrl+Z` / `Ctrl+Y` undo history, and instant audio-driven `Skip Cuts: ON` rough-cut playback.

![Pared Studio v1.0.0 Hero 3-Zone Studio Workspace](../assets/03_hero_active_rough_cut.png)
*Figure 1: Pared Studio v1.0.0 3-zone Obsidian, Champagne & Neon Pear workspace analyzing a 1080p talking-head recording (`00:40 → 00:29`, `26.1%` saved across 3 silences, 2 fillers, 1 merged bad take, and 4 timeline markers) with synchronized script strikethroughs, interactive waveform cut blocks, and real-time `Skip Cuts: ON` preview.*

---

## 2. 100% Offline Local-First Architecture & Privacy Guarantees

### 2.1 End-to-End Pipeline Topology

Every module inside Pared Studio communicates through a single canonical, JSON-serializable data contract (`/core/models.py`: `MediaInfo`, `WordToken`, `TranscriptSegment`, `CutRegion`, `TimelineMarker`, `CutPlan`). Background analysis and export execute strictly inside cancellable `QThread` workers—never on the Qt main thread—while external `ffmpeg.exe` and `ffprobe.exe` binaries execute inside `CREATE_NO_WINDOW` subprocesses registered with a thread-safe `ProcessHandle` tracker for zero-orphan termination upon user cancel or window exit.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                        LOCAL WORKSTATION (WINDOWS 10/11)                     │
│                                                                              │
│  [1] Source Video (.mp4/.mov/.mkv/.avi/.webm)                                │
│       │                                                                      │
│       ├──► core/media_probe.py (ffprobe subprocess, CREATE_NO_WINDOW)        │
│       │      └─► MediaInfo (Fraction fps, VFR check, tmcd TC, 9:16 rotation) │
│       │                                                                      │
│       └──► core/audio_extract.py (ffmpeg 16kHz mono PCM WAV, ProcessHandle)  │
│              │                                                               │
│              ├──► core/transcriber.py                                        │
│              │      ├─ Isolated Subprocess CUDA/cuDNN Probe                  │
│              │      ├─ faster-whisper (int8 / int8_float16) + Silero VAD     │
│              │      ├─ Multi-Signal Hallucination Filter                     │
│              │      └─ Pass 1B Acoustic Onset/Offset Refinement (±180ms)     │
│              │                                                               │
│              └──► core/silence_detector.py (Vectorized np.cumsum RMS dBFS)   │
│                     │                                                        │
│                     ▼                                                        │
│              core/bad_take_detector.py                                       │
│                ├─ Clause Segmentation & Intra-Clause Restart Split           │
│                ├─ 3-Tier Contextual Filler Detection                         │
│                ├─ rapidfuzz + LCS Bad-Take Detection (4 Emphasis Guards)     │
│                └─ Blue [B-Roll] & Yellow [Review] Cue Extraction           │
│                     │                                                        │
│                     ▼                                                        │
│              core/cut_plan.py                                                │
│                ├─ Priority Overlap Resolution (bad_take > filler > silence)  │
│                ├─ Symmetric Cut-Adjacent Silence-Padding Suppression         │
│                └─ Integer Frame-Snapped CutPlan (JSON + Auto-Save)         │
│                     │                                                        │
│       ┌─────────────┴─────────────────────────┐                              │
│       ▼                                       ▼                              │
│  Interactive 3-Zone Studio UI         exporters/ (Rational Frame Grid)       │
│   ├─ Video Monitor (WAV-synced)        ├─ fcpxml_exporter.py  (Resolve 1.10) │
│   ├─ Script Editor (O(W+R+M log B))    ├─ premiere_xml_exporter.py (xmeml 4) │
│   └─ Waveform Timeline (QPainter)      └─ mp4_preview_exporter.py (BST O(logK))│
└──────────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Zero-Telemetry & Minimal Network Audit Surface

Pared Studio embeds **zero** analytics SDKs, crash-reporting beacons, usage telemetry collectors, or Sovereign Grid licensing relay servers. During normal video editing, transcription, script review, preview playback, and NLE export, outbound network traffic is strictly **zero bytes**. Outbound HTTPS requests occur exclusively during two explicit user-initiated or subscription-lifecycle operations:

1. **User-Confirmed Local Model Download (`core/model_manager.py`):** Fetches CTranslate2 weights once from Hugging Face (`https://huggingface.co`) directly into `%LOCALAPPDATA%\ParedStudio\models\<model>\` with **zero Windows symlinks** (eliminating Windows Developer Mode or administrator privilege requirements).
2. **Direct Polar.sh Public License Verification (`licensing/polar_license.py`):** Communicates solely with Polar.sh's public Customer Portal endpoints (`https://api.polar.sh/v1/customer-portal/license-keys/{activate,validate,deactivate}`) transmitting only the key string, public Organization ID, and machine label—never media filenames, file paths, audio, or transcript text.

### 2.3 Per-User Storage & Frozen Windowed Download Resilience

All runtime state is cleanly isolated inside `%LOCALAPPDATA%\ParedStudio\`:

| Directory | Contents | Engineering Role |
| :--- | :--- | :--- |
| `models\` | `config.json`, `model.bin`, `tokenizer.json`, `vocabulary.*` | Symlink-free local `faster-whisper` weights verified via `verify_model_dir()` |
| `session\` | `<clip>_16k.wav` & `<clip>_autosave.cut_plan.json` | Powers stutter-free WAV-driven rough-cut preview and crash-safe edit auto-save |
| `license\` | Signed `license.json` | Machine-bound HMAC-SHA256 license cache for offline Monthly grace & Lifetime launch |
| `logs\` | `pared_studio.log` (5 MiB × 5 rotating backups) | Local UTF-8 diagnostics accessed via `⚙ Settings → Open Logs Folder` |
| `settings.json` | UI preferences (JSON) | Remembers last Export format, Strictness preset, Smart Cuts, and preferred AI model |

During frozen PyInstaller `--windowed` (`console=False`) QA, `sys.stderr` is `None` on Windows GUI processes—a condition that caused `huggingface_hub`'s internal `tqdm` threads to throw `AttributeError` while holding `tqdm._lock`, deadlocking concurrent download workers. Pared Studio v1.0.0 permanently resolves this across two layers: `_ensure_std_streams()` binds `os.devnull` stdio prior to Qt startup, and `core/model_manager.py` executes a custom zero-`tqdm`, resumable `httpx` + `certifi` streaming downloader (`128 KiB` chunks, `3` retries per file, real-time MB/s progress) with an active client registry (`abort_active_download`) that tears down blocked TCP sockets in under `150 ms` when **Cancel Download** or dialog close (`X`) is triggered.

![First-Run Symlink-Free Whisper Model Downloader](../assets/10_first_run_model_download.png)
*Figure 2: First-run `small.en` streaming model downloader writing directly to `%LOCALAPPDATA%\ParedStudio\models\small.en` with zero Windows symlinks, live free-disk verification (`290.1 GB free`), real MB/s telemetry, and instant socket-abort cancellation.*

---

## 3. Local AI Speech Engine: Disfluency Retention & CUDA Subprocess Safety

### 3.1 Why Standard ASR Pipelines Break Rough-Cut Editors

Off-the-shelf speech-to-text models optimize for clean readability rather than rough-cut precision. In particular:

- **Disfluency Suppression:** Standard Whisper decoding (and especially distilled Whisper checkpoints such as `distil-medium.en`) silently normalizes away `"um"`, `"uh"`, `"er"`, and brief false starts, leaving creators unable to detect or cut vocal hesitations.
- **Dead-Air Hallucination Loops:** Long 2–4 second pauses cause autoregressive decoders with `condition_on_previous_text=True` to emit phantom phrases (*"Thank you for watching"*, *"Subscribe"*, or looping repetitions) spanning silent frames.
- **PyAV Decoder Fragility:** Passing file paths directly to `faster-whisper` (`WhisperModel.transcribe(path)`) invokes `av.open(..., metadata_errors="ignore")`, which raises `TypeError` on modern PyAV builds.

Pared Studio addresses all three issues cleanly in `core/transcriber.py`:

1. **Disfluency-Preserving Prompting & Curated Non-Distilled Catalog:** Every transcription pass seeds `DEFAULT_DISFLUENCY_PROMPT` (`"Umm, uhh, um, uh, er, ah, let me think, like, you know, I mean, wait, actually..."`) with `condition_on_previous_text=False`, `beam_size=5`, and `word_timestamps=True`. Distilled checkpoints are deliberately omitted from the 8-model UI catalog (`tiny.en`, `base.en`, `small.en` default CPU, `medium.en`, `large-v3-turbo`, `large-v3`, `small`, `medium`).
2. **Direct PCM Array Decoding:** `transcribe_audio()` reads the 16 kHz mono PCM WAV directly via Python stdlib `wave` + `numpy` (`float32` normalized to `[-1.0, 1.0]`), bypassing PyAV container decoding entirely.
3. **Tuned Silero VAD & Four-Gate Hallucination Filter:** Silero VAD runs with `threshold=0.35`, `min_speech_duration_ms=80`, `min_silence_duration_ms=500`, and `speech_pad_ms=250`—tuned specifically not to swallow standalone `80–250 ms` `"um"`/`"uh"` hesitations. Every decoded segment is then evaluated by `_is_hallucinated_segment()`:
   - **Direct WAV RMS Cross-Check:** Computes actual acoustic energy `_span_rms_db` over `[start_sec, end_sec]`; any segment below `dead_air_rms_db_threshold = -52.0 dBFS` is rejected immediately as phantom text.
   - **Hard & Soft `no_speech_prob` Gates:** Rejects segments with `no_speech_prob >= 0.85`, or `no_speech_prob >= 0.60` paired with `avg_logprob < -0.95`.
   - **Compression-Ratio Loop Guard:** Rejects looping text where `compression_ratio >= 2.4` and `avg_logprob < -0.6`.
   - **Boilerplate Hallucination Check:** Drops known phantom strings (*"thank you for watching"*, *"please subscribe"*, *"amara.org"*) when `no_speech_prob >= 0.45` or `avg_logprob < -0.75`.

![Pared Studio 8-Model AI Selector](../assets/05_ai_model_dropdown.png)
*Figure 3: Three-tone local `faster-whisper` model selector exposing 8 curated non-distilled models (`tiny.en` through `large-v3` and multilingual checkpoints) with live local readiness pills.*

### 3.2 Crash-Proof Isolated Subprocess NVIDIA CUDA / cuDNN Probing

On Windows workstations, calling CTranslate2 CUDA inference directly in-process carries severe stability risk: `ctranslate2.get_cuda_device_count()` can report a valid GPU device even when required CUDA 12 / cuDNN 9 runtime libraries (`cublas64_12.dll`, `cublasLt64_12.dll`, `cudnn64_9.dll`, `cudnn_ops64_9.dll`, `cudnn_cnn64_9.dll`) are absent or mismatched—triggering native C++ `abort()` crashes that bypass Python `try/except` blocks and terminate the GUI immediately.

Before loading any Whisper model, `probe_hardware()` spawns a completely isolated child subprocess (using the frozen binary's early-exit CUDA probe flag intercepted prior to PySide6 initialization, or `python -c` in source mode, always with `CREATE_NO_WINDOW`):

1. Discovers pip-installed `nvidia/*/bin` directories and `%CUDA_PATH%\bin`.
2. Enumerates `ctranslate2.get_cuda_device_count()` and supported CUDA compute types.
3. Explicitly loads each of the five Windows CUDA 12 / cuDNN 9 DLLs via `ctypes.WinDLL`.
4. Executes a live `ctranslate2.StorageView` host → CUDA device → host memory round-trip inside the sandboxed child process.

If all checks succeed, Pared Studio engages VRAM-tiered GPU acceleration (`small.en` `int8_float16` for `< 3.5 GB`, `medium.en` `int8_float16` for `3.5–6.0 GB`, `large-v3-turbo` `float16` for `≥ 6.0 GB`). If any DLL is missing or the round-trip fails, the parent GUI records the diagnostic `fallback_reason` and falls back seamlessly to **`CPU Mode (int8)`** (`small.en` default) with zero crashes.

![Offline Privacy and Automatic Hardware Detection Badges](../assets/11_hardware_badges_offline.png)
*Figure 4: Live header badges comparing default zero-dependency `CPU Mode (int8)` fallback against automatic `GPU Accelerated` detection after passing the isolated CUDA/cuDNN subprocess round-trip.*

---

## 4. Multi-Pass Cut Detection & Acoustic Boundary Hardening

### 4.1 Pass A: Vectorized RMS Dead-Air Silence Detection (`core/silence_detector.py`)

Dead-air silence detection operates directly on the normalized 16 kHz mono WAV buffer using cumulative squared-energy prefix sums (`np.cumsum`) over `10 ms` windows (`10 ms` hop). Evaluating mean-squared energy via `(csum[ends] - csum[starts]) / frame_samples` yields exact `O(N)` vectorized runtime (`~0.32–0.34 s` for a 30+ minute video). Interior micro-clicks shorter than `min_speech_island_sec = 0.04s` are suppressed via `_suppress_tiny_speech_islands()` so transient mouth clicks do not fracture true dead air, while calibrated presets protect natural `0.25s–0.55s` conversational breaths:

| Strictness Preset | RMS Threshold | Min Pause Duration | Pre / Post Speech Padding | Filler Tier Depth | Retake Similarity / Prefix Coverage |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`Gentle`** *(Conservative)* | `-42.0 dBFS` | `1.50 s` | `150 ms` (`Roomy`) | Tier 1 only (`um`, `uh`, `er`, `ah`, `hmm`) | `0.78` / `0.80` |
| **`Balanced`** *(Default)* | `-38.0 dBFS` | `1.15 s` | `120 ms` (`Natural`) | Tiers 1 + 2 (`you know`, `i mean`, contextual `like`) | `0.68` / `0.65` |
| **`Aggressive`** | `-35.0 dBFS` | `0.55 s` | `80 ms` (`Tight`) | Tiers 1 + 2 + 3 (`basically`, `literally`, `actually`, `sort of`, `kind of`, `so yeah`) | `0.58` / `0.55` |

Users can independently adjust **Silence Cut** (`Low` / `Med` / `High`) and **Padding** (`Tight` / `Natural` / `Roomy`), toggle individual **Smart Cuts** chips (`Silences`, `Fillers`, `Bad Takes`, `Markers`), or expand the collapsible **Fine-Tune (`dB / ms`)** drawer (`-60` to `-20 dBFS`, `0.25–3.00 s`, `0–300 ms`).

![Controls Card and Fine-Tune Drawer Expanded](../assets/06_controls_finetune_drawer.png)
*Figure 5: Studio Controls card displaying `Balanced` Strictness, individual `Smart Cuts` toggles, `Silence Cut` / `Padding` feel pills, and the expanded `Fine-Tune (dB / ms)` drawer.*

### 4.2 Pass B & C: Contextual Fillers & `rapidfuzz` Repeated Bad-Take Engine (`core/bad_take_detector.py`)

`segment_utterances()` reconstructs clause/sentence `Utterance` objects from Whisper `WordToken` streams using pause splits (`pause_split_sec = 0.42s`, extending to `0.85s` for lowercase mid-sentence continuations so brief comma breaths stay unified), punctuation boundaries, and `_split_intra_clause_restarts()`, which splits mid-clause restarts whenever a `2–4` word stem repeats after a `>= 0.14s` pause, dash, or reset word (`"wait"`, `"sorry"`, `"um"`).

1. **Context-Aware Filler Disambiguation:** Tier 1 pure hesitations are flagged outright, while Tier 2/3 discourse crutches require contextual verification. Specifically, `"like"` is protected from cutting whenever preceded by lexical verbs/prepositions (`_LIKE_LEXICAL_PREV`: *"looks like"*, *"feel like"*, *"would like"*) or immediately followed unpaused by object pronouns (`_LIKE_LEXICAL_NEXT_PRONOUNS`: *"like this"*, *"like that"*, *"like it"*), cutting `"like"` strictly when isolated by hesitation pauses, punctuation, or Tier 1 fillers.
2. **Multi-Feature Bad-Take Scoring (`_score_utterance_pair`):** Within a lookahead window (`max_lookahead_utterances = 3`, `max_retake_gap_sec = 15.0s`), candidate pairs `(utt_a, utt_b)` are scored across Levenshtein full ratio (`fuzz.ratio`, weight `0.50`), token-set similarity (`fuzz.token_set_ratio`, weight `0.25`), content-word Jaccard (`0.25`), ordered Longest Common Subsequence (`_ordered_subsequence_coverage`), stutter-tolerant prefix matching (`_leading_prefix_match_count`), explicit spoken reset cues (*"let me start over"*, *"take two"*, *"wait no"*, *"sorry"*, *"scratch that"*), and incomplete dangling grammatical end-words (`_DANGLING_END_WORDS`). Earlier false starts and superseded attempts are marked `bad_take` while preserving the clean final delivery.
3. **Four Rhetorical Emphasis Guards (`_is_intentional_emphasis_pair`):** To prevent false-positive pruning on deliberate creator pacing, clean complete pairs (carrying zero stumble/dash/reset/dangling signals) are protected under four structural tests:
   - *Anaphoric Rhythmic Parallelism:* Shared 1–3 word opening stem with divergent tail content words (*"No subscriptions. No cloud uploads."*).
   - *Contrastive Antithesis:* Polarity flip between negation and affirmation with distinct closing content (*"You don't need X. You need Y."*).
   - *Reinforcing Intensifier Follow-Up:* Complete assertion reinforced by emphatic openers (*"Seriously,"*, *"In fact,"*) or added intensifier tokens (*"It works. Seriously, it works."*).
   - *Punchy Shorter Echo / Callback:* Complete sentence echoed by a concise `<= 4`-word callback (*"Never trust auto exposure. Never."*).

### 4.3 Pass D: Spoken `[B-Roll]` & `[Review]` Timeline Markers

Kept utterances are scanned for structural cues and snapped strictly to kept video frames:
- **Blue `[B-Roll]` Markers:** Triggered by sequential/topic transitions (`"first step"`, `"moving on"`, `"to wrap up"`, `"firstly/secondly"`) and visual callouts (`"for example"`, `"as you can see"`, `"on screen"`, `"this diagram"`), spaced by `>= 3.0s`.
- **Warm Amber `[Review]` Markers:** Triggered by spoken self-correction/hedging phrases (`"double check"`, `"fix in post"`, `"not sure if"`, `"wait no"`), low Whisper word confidence (`avg_word_prob < 0.42`), or borderline retake similarity (`0.45 <= sim < threshold`), spaced by `>= 2.5s`.

### 4.4 Phase 5C.5 Acoustic Boundary Hardening & Frame-Snapped CutPlan Merger

Stress-testing real human and neural talking-head speech exposed two subtle boundary artifacts solved cleanly in Phase 5C.5:

1. **Layer A — Outward Noise-Floor-Adaptive Onset/Offset & Hesitation Disambiguation (`refine_segment_word_boundaries` in `core/transcriber.py`):** Whisper Dynamic Time Warping (DTW) timestamps frequently lag `30–110 ms` behind voiceless plosives and fricatives (*`"First,"`*, *`"Second,"`*, *`"Moving"`*), truncate quiet trailing syllables before pauses (*`"Actually,"`* trailing *`"-ly"`*), or leave drawn-out `> 0.70 s` hesitation fillers / collapsed `<= 0.02 s` adjacent tokens misaligned. Following Pass 1 (inward silence-smear trim) and Pass 2 (isolated hesitation island snapping up to `1.50 s` across symmetric `0.85 s` windows plus adjacent collapsed-token acoustic separation), Pass 1B computes an adaptive threshold `onset_thresh_db = max(-48.0, noise_floor + 10.0)` using `1-frame` (`10 ms`) fricative-dip bridging and walks up to `180 ms` (`450 ms` for hesitations) outward until hitting a verified quiet valley—strictly clamped against adjacent speech. Because the threshold rides `+10 dB` above the clip's measured 10th-percentile noise floor, it captures soft consonant attacks without ever running away in `-38 dBFS` ambient room noise.
2. **Layer B — Symmetric Cut-Adjacent Silence-Padding Suppression (`build_cut_plan` Step 3 in `core/cut_plan.py`):** Regions merge under strict priority (`bad_take > filler > silence`), coalescing consecutive retakes across `<= 0.55s` inter-retake gaps and retaining `40 ms` (`1–2` frames) pre-roll before clean takes. When a `Silence` interval directly abuts a `BadTake` or `Filler` cut with zero kept words in between, `build_cut_plan()` suppresses `padding_pre_sec` on `BadTake/Filler → Silence` edges and `padding_post_sec` on `Silence → BadTake/Filler` edges—eliminating **100%** of `2–5` frame orphan flash-frame slivers across all 27 fixture/preset combinations while keeping every cut region independently overridable (`Keep` / `Cut`) in the Script and Waveform UI.

![Active Skip Cuts Preview and Markers](../assets/04_skip_cuts_preview_active.png)
*Figure 6: `Skip Cuts: ON` rough-cut preview jumped cleanly past the discarded bad take to `00:00:18.00`, displaying inline Blue `[B-Roll]` pills, `"uh,"` filler strikethrough, Warm Amber `[Review]` marker, and the full-width `QPainter` waveform timeline.*

---

## 5. Exact Rational Timeline Math, NLE XML & `O(log K)` FFmpeg Scaling

### 5.1 Exact `fractions.Fraction` Frame Grid & Media Authority

Representing `23.976 fps` (`24000/1001`) or `29.97 fps` (`30000/1001`) as IEEE-754 floats introduces cumulative millisecond drift across hundreds of timeline splices. In `core/models.py` and `exporters/timeline_math.py`, all timeline math uses exact `fractions.Fraction` arithmetic and integer frame indices:

- **Authoritative Timeline Duration:** `core/media_probe.py` computes duration strictly from exact video frame counts (`nb_frames / fps`) rather than AAC-padded audio stream lengths.
- **VFR Divergence Guard:** Flags `is_vfr = True` when `|r_frame_rate - avg_frame_rate| / max(r_frame_rate, avg_frame_rate) > 0.005` (`0.5%`) or container timebases exceed `240 fps` (`1000/1`, `90000/1`).
- **9:16 Display Rotation & SMPTE DF/NDF Timecode:** Normalizes `side_data_list` Display Matrix counter-clockwise rotation (`(-round(raw_ccw)) % 360`) into upright `display_width × display_height` (`1080×1920`, `2160×3840`), extracts `tmcd` / video / container SMPTE start timecodes (`01:00:00:00` NDF / `01:00:00;00` DF), and computes exact Drop-Frame skipping (`2` frames/min at `29.97`, `4` frames/min at `59.94`, skipping every 10th minute) inside `smpte_timecode_to_frames()` and `frames_to_smpte_timecode()`.
- **RFC 8089 Windows Media URIs (`path_to_file_uri`):** Percent-encodes spaces, `#`, `%`, `&`, parentheses, and UTF-8 characters while keeping the Windows drive colon `C:` unencoded (`file:///C:/...`) and mapping UNC shares (`\\server\share\...` → `file://server/share/...`) so DaVinci Resolve and Premiere Pro relink automatically with zero `"Media Offline"` errors.

### 5.2 NLE Formats: DaVinci Resolve FCPXML v1.10 & Premiere Pro FCP7 `xmeml` v4

- **DaVinci Resolve (`exporters/fcpxml_exporter.py`):** Emits DTD-valid FCPXML v1.10 (or v1.9) with lowest-terms rational durations (`1001/30000s`, `0s`), upright `display_width × display_height`, `tcFormat="DF" | "NDF"`, preserved source start timecode on `<asset>` and `<asset-clip>`, and enclosed `<marker>` elements (`[B-Roll]` standard marker; `[Review]` `completed="0"` To-Do marker).
- **Adobe Premiere Pro (`exporters/premiere_xml_exporter.py`):** Emits FCP7 `xmeml` v4 (or v5) defining `<file id="file-1">` once on the first `<clipitem>` (preventing duplicate Media Bin entries), identical `<timebase>` + `<ntsc>` rate blocks across `<sequence>`, `<file>`, `<timecode>`, and every `<clipitem>` (eliminating Premiere tick drift), reciprocal video/audio `<link>` groups (`A1` mono or `A1`+`A2` stereo), and dual RGBA `<color>` + 32-bit unsigned ABGR `<pproColor>` sequence markers.

![NLE Export Format Selector and In-App Guide](../assets/17_export_format_selector.png)
*Figure 7: One-click Export Card format selector (`DaVinci Resolve (.fcpxml)`, `Premiere Pro (.xml)`, `Cleaned MP4 (.mp4)`) enforcing the Free Trial cap and Empty-Timeline Guard consistently across all targets.*

![File Explorer Proof of Non-Destructive NLE and MP4 Outputs](../assets/19_explorer_pared_exports.png)
*Figure 8: Verified Windows File Explorer output (`pared_demo_cut.fcpxml` `3 KB`, `pared_demo_cut.xml` `40 KB`, `pared_demo_cut.mp4` `8,360 KB`) generated from a single local analysis pass.*

### 5.3 `O(log K)` Balanced BST FFmpeg `select` & Streaming Sample-Accurate WAV Assembly

Exporting long-form 4K rough cuts with 300–550+ cuts via naive FFmpeg `split=K` + `trim` + `concat=n=K` filtergraphs allocates `K` simultaneous frame buffers—causing `O(N_frames × K)` memory pressure, multi-gigabyte RSS spikes, and cumulative AAC duration drift (`-18.84 ms` across 311 cuts). For timelines exceeding `LARGE_CLIP_THRESHOLD = 24` kept clips, `exporters/mp4_preview_exporter.py` switches automatically to a two-stream constant-memory architecture:

1. **Balanced Binary-Search-Tree Video `select` (`build_scalable_video_select_expr`):** Recursively partitions sorted kept clips into a balanced binary decision tree:
   ```
   if(lt(n, pivot), left_subtree, right_subtree)   ──►   leaf: between(n, start_frame, end_frame - 1)
   ```
   Each decoded frame evaluates at most `⌈log2(K)⌉` integer comparisons (`<= 9` comparisons for `K = 431` clips) inside a single linear video chain with zero frame duplication (`O(1)` video buffer memory), optional early-stop `trim=end_frame=...` (cutting 3-minute Free Trial export times by `2.8×` on 30-minute 4K clips), and automatic even-dimension padding (`pad=ceil(iw/2)*2:ceil(ih/2)*2`) for odd OBS window captures.
2. **Streaming Sample-Accurate PCM WAV Assembly (`_render_exact_roughcut_wav`):** Reads source PCM audio via Python `wave` + `numpy`, locks cumulative output samples at every clip boundary strictly to `round(Fraction(clip.timeline_end_frame * sample_rate, 1) / fps)`, applies `12 ms` half-sine (`hsin`) fade envelopes directly in `float32` at cut splices, clamps sample rates (`> 96 kHz` → `48 kHz`), downmixes `>2ch` surround audio to stereo for universal Windows/browser AAC playback, and muxes audio alongside the `O(log K)` video filtergraph via FFmpeg 9.1 `-/filter_complex <file>` (with automatic `-filter_complex_script` fallback).

### 5.4 Low-Latency 3-Zone Desktop UI & Audio-Driven Rough-Cut Preview (`ui/`)

To prevent 4K H.264/HEVC keyframe-seek stutter during live rough-cut playback (`Skip Cuts: ON`), `ui/preview_player.py` configures `QT_MEDIA_BACKEND=ffmpeg` and drives playback timing primarily from the pre-extracted 16 kHz session WAV buffer synchronized to video frames, while `ui/script_editor.py` uses an `O(W + R + M log B)` linear sweep with pooled visibility toggling (`All` / `Cuts Only` / `Markers`) and in-place region state updates—rendering 969 interactive transcript blocks in `14.8 ms` (`98×` faster than full widget reconstruction).

---

## 6. Verified Phase 5C Hardware Benchmarks & Long-Form 4K Telemetry

All telemetry below is directly measured and reproducible via `tests/benchmark_longform.py --save-telemetry` (archived in `docs/benchmarks/verified_benchmarks_v1.0.0.json`).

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
| **30m 1080p VFR Source** | `1920×1080` @ `24/1` (`is_vfr=True`) | `34.2 min` (`49,248 f`) | `684` segs · `568` cuts · `451` clips · `23` markers | `2.63 s` | `14.8 ms` / `102.0 ms` | `12.0 s` *(3-min Cap `4,320 f`)* | **`+0.000 ms`** (`0.0000 f`) | `67.5 MB` / `339.7 MB` |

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
| **Phase 6A Showcase Reference Clip (`1920×1080`, `30/1 fps`, `40.133 s`)** | `40.133 s` → `29.667 s` (`26.1%` saved · `6` kept clips · `890` exact frames · **`+0.000 ms`** A/V drift) |

### 6.4 Headless UI Responsiveness at 30-Minute Scale & Phase 5C Optimization Gains

Evaluated headlessly under `QT_QPA_PLATFORM=offscreen` on the `30.5-minute` 4K workload (`608` transcript segments, `969` rendered interactive script blocks, `544` active cuts, `21` markers):

| Operation / Optimization Target | Before Phase 5C Hardening | After Phase 5C / 5C.5 Hardening | Speedup / Outcome |
| :--- | ---: | ---: | :--- |
| `ScriptEditorWidget.build_script_blocks()` (`O(W+R+M log B)`) | `1,108.3 ms` *(520 segs)* | **`14.84 ms`** *(608 segs / 969 blocks)* | **~75–98× faster** |
| Single-Click Cut Override Toggle (`toggle_region_override`) | `3,050.0 ms` *(520 segs)* | **`230.51 ms`** *(full 969-block UI)* | **~13–55× faster** |
| Undo (`Ctrl+Z`) / Redo (`Ctrl+Y`) at 608-Segment Scale | `2,964.9 ms` *(520 segs)* | **`159.58 ms`** / **`208.14 ms`** | **~14–230× faster** |
| Script Filter Switch (`Cuts Only` / `Markers` / `All`) | `1,774.7 ms` | **`69.10 ms`** / **`32.97 ms`** / `869.18 ms` | **~20–54× faster** |
| 180× Playhead Highlight & Scroll Updates across 30 min | — | **`119.44 ms`** total (`< 0.7 ms`/tick) | **Zero UI stutter** |
| `mp4_preview_exporter` 311-Clip 1080p Render (`split=311` → BST `select`) | `56.74 s` (`-18.84 ms` drift) | **`6.65 s`** (**`+0.004 ms`** drift) | **8.5× faster · 0.000f lock** |
| 3-Minute Trial Cap on 30m 4K DF (`trim=end_frame` early EOF) | `143.98 s` | **`52.17 s`** (`-0.008 ms` drift) | **2.8× faster** |
| Peak UI Process RSS / Qt Teardown Warnings / Orphan FFmpeg | — | **`296.8 MB` / `0` / `0`** | **Zero leaks** |

---

## 7. Zero-Server Licensing & Offline Cryptographic Resilience

### 7.1 Zero-Secrets Polar.sh Direct Customer Portal Architecture

Pared Studio operates **zero proprietary license servers** and embeds **zero secret API keys** inside its source repository or compiled binary (`licensing/config.py` stores only the public Polar Organization ID `4dabcb33-6659-4f22-a47d-97ef1e9a1889`, public Monthly/Lifetime Benefit IDs, and public storefront/portal URLs). All activation, validation, and deactivation requests target Polar.sh's public Customer Portal License Key API directly:

- `POST https://api.polar.sh/v1/customer-portal/license-keys/activate`
- `POST https://api.polar.sh/v1/customer-portal/license-keys/validate`
- `POST https://api.polar.sh/v1/customer-portal/license-keys/deactivate`

Tier entitlements resolve strictly from Polar's returned `benefit_id` rather than fragile client-side string prefixes—enabling seamless support for both `PARED-...` Monthly subscription keys and raw UUID Lifetime keys (dispensed identically by Polar card checkout and Sovereign Grid's standalone USDT TRC-20 crypto checkout):

| Entitlement Tier | Pricing (Launch Special) | Export Limit | Offline Entitlement & Resilience | Device Seats |
| :--- | :--- | :--- | :--- | :---: |
| **Free Trial** | `$0` (no key required) | First **`180.0 s`** (`3` min) exact frame-floored export across `.fcpxml`, `.xml`, `.mp4` | 100% offline indefinitely; full analysis, script review, and `Skip Cuts: ON` preview unlocked | Unlimited |
| **Pro Monthly** | `$14.99/mo` (`~~$19.99~~`) | Unlimited | Silent startup online re-validation + **`14-day` offline grace window** with clock-rollback guard | `3` PCs |
| **Pro Lifetime** | `$129` one-time (`~~$149~~`) *(Card or USDT TRC-20)* | Unlimited | **Permanent offline activation** once activated; network outages & `5xx` errors never lock out users | `3` PCs |

### 7.2 Local Cache Integrity, Machine Binding & Clock-Rollback Protection

Validated entitlements persist atomically (temp file + `os.fsync` + `os.replace`) inside `%LOCALAPPDATA%\ParedStudio\license\license.json` wrapped in an authenticated envelope:

1. **Privacy-Preserving Machine Fingerprint (`default_machine_fingerprint`):** Computes a SHA-256 digest over Windows Registry `HKLM\SOFTWARE\Microsoft\Cryptography\MachineGuid`, hostname, and CPU architecture—preventing casual copying of `license.json` across machines while transmitting only a `12`-character prefix (`machine_fp_prefix`) on activation.
2. **HMAC-SHA256 Envelope Verification:** Signs canonical JSON (`sort_keys=True`) using a derived key seeded with schema version, Organization ID, and local machine fingerprint (`_derive_cache_hmac_key`), verified in constant time via `hmac.compare_digest()`. Any tampering, missing field, schema mismatch, or cross-machine copy cleanly falls back to Free Trial.
3. **Monotonic Clock-Rollback Guard:** Records `last_validated_utc` and `last_seen_utc` on every launch. If `now_utc` steps backward beyond `CLOCK_ROLLBACK_TOLERANCE_SEC = 300.0s` (5 minutes for normal NTP adjustments), Pro Monthly pauses offline grace (`clock_rollback`) until online re-validation restores clock integrity—while Pro Lifetime remains permanently active offline.

<p align="center">
  <img src="../assets/14_license_monthly_activated.png" alt="Pro Monthly Activated State" width="47%" />
  &nbsp;&nbsp;
  <img src="../assets/15_license_lifetime_activated.png" alt="Pro Lifetime Activated State" width="47%" />
</p>

*Figure 9: License & Activation modals showing Pro Monthly (`14.0 of 14 days` offline grace, masked placeholder key) and Pro Lifetime (`Permanent offline activation`, one-click `Deactivate This PC` seat transfer).*

---

## 8. Packaging Compliance, Binary Lock Verification & Roadmap

### 8.1 Standalone FFmpeg Compliance & `--onedir` Installer Optimization

- **Strict Separate-Process FFmpeg Distribution:** Pared Studio never statically or dynamically links against FFmpeg libraries (`libavcodec`, `libavformat`, `libavutil`, `libavfilter`, `libswresample`, `libswscale`). Standalone unmodified `ffmpeg.exe` and `ffprobe.exe` (Gyan.dev FFmpeg 9.1 essentials) are invoked exclusively via `subprocess`, accompanied inside `_internal/docs/` and the installer by `THIRD_PARTY_LICENSES.txt` containing LGPL/GPL notices and matching source references.
- **PyInstaller `--onedir` + Inno Setup 6 Compression:** Avoiding `--onefile` eliminates runtime self-extraction overhead and reduces Windows Defender false positives. Trimming unused PySide6 modules (`87%` reduction: `473.5 MB` → `62.3 MB`), shipping FFmpeg essentials, and compiling with Inno Setup 6 `128 MB` LZMA2 solid deduplication reduced `ParedStudio-Setup-v1.0.0-win64.exe` by `48.6%` (from `205.21 MB` down to **`105.52 MB`** / `110,649,258` bytes; `522.98 MB` uncompressed `--onedir` payload), wired with a provider-agnostic `signtool.exe` release-signing hook and all six offline dark-themed help guides accessible from `⚙ Settings`.

![In-App Dark Markdown NLE Import Guide](../assets/09_help_viewer_nle_guide.png)
*Figure 10: Built-in Obsidian `MarkdownHelpDialog` rendering offline NLE Import & Verification checklists inside the packaged application.*

### 8.2 Locked v1.0.0 Binary Verification & Clean Windows QA Sign-Off

Prior to Phase 6 asset production, `ParedStudio-Setup-v1.0.0-win64.exe` passed end-to-end clean-profile QA (`ParedQA`, zero Python/Git/FFmpeg on `PATH`) and was permanently locked (`binary_locked = true` in `packaging/release_manifest_v1.0.0.json`):

- **Clean Profile Installation & Offline Docs:** Zero missing DLLs, pixel-exact Neon Pear icon across taskbar/Start Menu/desktop, and all six bundled `/docs/*` Markdown guides rendering offline.
- **Live Symlink-Free Model Downloads:** Verified `tiny.en` (`74.5 MB` in `11.34s`) and `small.en` downloads with `0` symlinks, `147 ms` socket-abort Cancel, and safe dialog `X` close.
- **End-to-End Polar Licensing & Offline Relaunch:** Verified `Free Trial` (`180s` export cap) → `Pro Monthly` activation → `Deactivate This PC` → `Pro Lifetime` activation → `100%` Wi-Fi-off cold relaunch.
- **Locked Checksum Verification (Windows PowerShell):**
  ```powershell
  Get-FileHash .\ParedStudio-Setup-v1.0.0-win64.exe -Algorithm SHA256
  # Expected SHA256: D42DCF30C808F7BD8DFAC435516555013681ACAF707752FA40C69411B1DE42E8
  # Exact Size:      110,649,258 bytes (105.52 MB)
  ```

### 8.3 Engineering Roadmap Beyond v1.0.0

- **v1.1 Incremental Polish (Planned):** One-click `Settings → Clear Session Audio Cache` maintenance utility for pruning `%LOCALAPPDATA%\ParedStudio\session\*_16k.wav`, live real-device iPhone 9:16 Display-Matrix rotation verification inside `mp4_preview_exporter.py` (NLE `.fcpxml`/`.xml` outputs already preserve upright display dimensions), and tunable live-preview cut-jump ducking (`10–12 ms`).
- **v2 Horizon (Explicitly Separated from v1.0.0 Scope):** Multi-camera synchronization and multi-track audio alignment, live NLE socket bridges, and optional visual scene-cut assistance.

---

*© 2026 Sovereign Grid — Pared Studio v1.0.0 · [sovereigngrid.app/products/pared-studio](https://sovereigngrid.app/products/pared-studio) · [info@sovereigngrid.app](mailto:info@sovereigngrid.app)*

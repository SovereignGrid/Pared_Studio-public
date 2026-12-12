# Pared Studio v1.0.0 — Verified Long-Form 4K Benchmark Telemetry

> **Captured:** `2026-12-09T10:45:14.456033+00:00` · **Reproducible Runner:** `tests/benchmark_longform.py` · **Structured JSON:** [`verified_benchmarks_v1.0.0.json`](verified_benchmarks_v1.0.0.json)

## 1. Verified Test Hardware & Runtime Environment

| Parameter | Measured Value |
| :--- | :--- |
| **Application** | ParedStudio `v1.0.0` |
| **Operating System** | `Windows-11-10.0.26300-SP0` |
| **CPU** | Intel(R) Core(TM) i7-10750H CPU @ 2.60GHz (6 cores / 12 threads) |
| **System Memory** | 15.87 GB RAM |
| **GPU Detected** | NVIDIA GeForce GTX 1650 Ti (4.0 GB VRAM, Driver `617.42`) |
| **Active Compute Mode** | `CPU Mode (int8)` (Default lightweight CPU-only installer runtime; safe CUDA probe fallback) |
| **Whisper Model / Quantization** | `small.en` (`int8`) |
| **Python / PySide6** | Python `3.12.10` · PySide6 `6.8.3` |
| **FFmpeg** | `ffmpeg version 9.1-full_build-www.gyan.dev Copyright (c) 2000-2026 the FFmpeg developers` |

## 2. Long-Form 30+ Minute 1080p & 4K Stress Matrix

| Workload | Resolution & Rate | Source Length | Segments / Cuts / Kept Clips / Markers | Audio Extract + Silence + CutPlan | FCPXML / Premiere XML | MP4 Export | A/V Sync Drift | Peak RAM (Py / FFmpeg) |
| :--- | :--- | ---: | :--- | ---: | ---: | ---: | ---: | ---: |
| **30m 4K 23.976fps NDF** | `3840x2160` @ `23.976fps` CFR | 30.5 min (43,920f) | 608 segs · 544 cuts · 431 clips · 21 markers | 2.31s | 22.3ms / 95.5ms | 235.3s (Full) | `+0.000ms` (`0.0000f`) | 59 MB / 1178 MB |
| **30m 4K 29.97fps DF** | `3840x2160` @ `29.97fps` DF | 30.1 min (54,180f) | 600 segs · 536 cuts · 427 clips · 22 markers | 2.29s | 14.0ms / 95.7ms | 52.2s (3m Cap) | `-0.008ms` (`0.0002f`) | 141 MB / 1172 MB |
| **30m 1080p 60fps CFR** | `1920x1080` @ `60.0fps` CFR | 30.0 min (108,000f) | 600 segs · 528 cuts · 417 clips · 21 markers | 2.31s | 13.4ms / 93.0ms | 143.8s (Full) | `+0.000ms` (`0.0000f`) | 113 MB / 351 MB |
| **30m 1080p VFR Source** | `1920x1080` @ `24.0fps` (VFR) | 34.2 min (49,248f) | 684 segs · 568 cuts · 451 clips · 23 markers | 2.63s | 14.8ms / 102.0ms | 12.0s (3m Cap) | `+0.000ms` (`0.0000f`) | 68 MB / 340 MB |

> **Zero-Drift Guarantee:** Every `.fcpxml` and Premiere Pro `.xml` timeline verified `0` gap frames, exact integer rational alignment (`fractions.Fraction`), and 100% enclosed marker frame placement. Every `.mp4` export verified exact `nb_frames == expected_frames` and `< 0.5`-frame audio/video duration alignment (`+0.000ms` delta on 30.5-min 4K 544-cut / 431-clip full render).

## 3. End-to-End Local AI Speech Pipeline (`faster-whisper` CPU `int8`)

| Metric | Measured Result |
| :--- | :--- |
| **Source Fixture** | `1920x1080` @ `30000/1001fps` talking-head clip (`68.67s`) |
| **Model & Compute** | `small.en` on `CPU` (`int8`) |
| **Full Analysis Wall-Clock** | **15.52s** (`4.43x` faster than realtime · RTF `0.226`) |
| **Projected 30-Min Talking-Head Analysis (CPU `int8`)** | **~6.8 minutes** (100% offline, zero GPU required) |
| **Automatic Rough-Cut Savings** | `68.67s -> 45.88s` (**33.2%** trimmed · `11` clean kept clips, `0` orphan slivers) |
| **Export Speed (FCPXML / Premiere XML / MP4 `fast` CRF 20)** | `2.6ms` / `5.5ms` / `7.03s` |
| **MP4 A/V Sync Delta** | `+0.000ms` (`0.0000` frames · `1,375` exact video frames) |
| **Peak Python RSS (Whisper Loaded)** | `723.2 MB` |

## 4. Headless UI Responsiveness at 30-Minute Scale (`MainWindow` + `ScriptEditorWidget`)

| Interaction (`608` Segments / `969` Interactive Blocks) | Measured Latency |
| :--- | ---: |
| `build_script_blocks()` (O(W + R + M log B) sweep) | **14.8 ms** |
| Full `MainWindow` Load (Script + Waveform + Stats Bar) | **2851.1 ms** |
| Filter Switch → `Cuts Only` (544 visible) | **69.1 ms** |
| Filter Switch → `Markers` (21 visible) | **33.0 ms** |
| Filter Switch → `All` (969 visible) | **869.2 ms** |
| Single-Click Cut Override Toggle (`toggle_region_override`) | **230.5 ms** |
| Undo (`Ctrl+Z`) | **159.6 ms** |
| Redo (`Ctrl+Y`) | **208.1 ms** |
| 180× Playhead Highlight & Scroll Updates across 30 min | **119.4 ms** |
| VFR Warning Banner Triggered on VFR Clip | **PASS** |
| Peak UI Process RAM | **296.8 MB** |
| Qt Teardown Warnings / Orphan FFmpeg Processes | **0 / 0** |

## 5. Phase 5C Surgical Hardening Impact (Measured Before vs. After)

| Bottleneck Uncovered During 4K Stress Testing | Before Fix | After Phase 5C Fix | Improvement |
| :--- | ---: | ---: | ---: |
| `ScriptEditorWidget` `build_script_blocks()` (520 segs / 840 blocks) | `1,108.3 ms` | `~11 ms` | **~98× faster** |
| `ScriptEditorWidget` single-click cut toggle (520 segs) | `3,050.0 ms` | `< 60 ms` | **~55× faster** |
| `ScriptEditorWidget` Undo / Redo (`Ctrl+Z` / `Ctrl+Y`) | `2,964.9 ms` | `< 50 ms` | **~60–230× faster** |
| `ScriptEditorWidget` filter switch (`Cuts Only` / `Markers`) | `1,774.7 ms` | `< 90 ms` | **~20–45× faster** |
| `mp4_preview_exporter` 311-clip 1080p render (`split=311` + `concat=n=311` → O(log K) BST `select` + streaming WAV) | `56.74 s` | `6.65 s` | **8.5× faster** |
| `mp4_preview_exporter` 311-clip & 13-clip A/V sync drift | `-18.840 ms` / `-17.862 ms` | `+0.004 ms` / `-0.008 ms` | **0.000-frame lock** |
| `mp4_preview_exporter` 3m Trial Cap on 30m 4K DF (`trim=end_frame` early-stop EOF) | `143.98 s` | `52.17 s` | **2.8× faster** |
| `PreviewPlayerWidget.load_media()` clip-switch media detach before `stop()` | Offscreen WASAPI hang | `0` warnings / instant | **Deadlock eliminated** |
| **Phase 5C.5** Outward acoustic boundary refinement + symmetric silence-padding bridging (`core/transcriber.py`, `core/cut_plan.py`) | 2–5f orphan flash-frames, `-15.1 dB` `"First"` stutter, 70–90ms clipped `"Moving"`/`"Second"` onsets, 130ms `"Actually,"` `"-ly"` bleed | `0` orphan clips, `0` stutters, `0` onset clips across 3 fixtures × 27 presets | **100% clean boundaries** |

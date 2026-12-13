<p align="center">
  <img src="assets/brand/pared_studio_wordmark.png" alt="Pared Studio" width="440" />
</p>

<h1 align="center">Pared Studio v1.0.0 — Official Releases, Whitepaper &amp; Technical Showcase</h1>

<p align="center">
  <strong>100% Offline Windows 10/11 Rough-Cut Editor for Talking-Head Footage</strong><br/>
  Frame-exact <strong>DaVinci Resolve (.fcpxml)</strong>, <strong>Adobe Premiere Pro (.xml)</strong>, and <strong>Cleaned MP4 (.mp4)</strong> rough cuts — zero cloud uploads, zero recurring compute fees.
</p>

<p align="center">
  <a href="whitepaper/PARED_STUDIO_WHITEPAPER.pdf"><img src="https://img.shields.io/badge/Technical_Whitepaper-v1.0.0_PDF-B9F352?style=for-the-badge&logoColor=0C0D10" alt="Technical Whitepaper PDF" /></a>
  <a href="docs/benchmarks/VERIFIED_BENCHMARKS.md"><img src="https://img.shields.io/badge/4K_Drift-+0.000ms-D8B982?style=for-the-badge" alt="4K Zero Drift" /></a>
  <a href="SHA256SUMS.txt"><img src="https://img.shields.io/badge/Installer-105.52_MB_Win64-181B22?style=for-the-badge" alt="Windows Installer" /></a>
  <a href="https://sovereigngrid.app/products/pared-studio"><img src="https://img.shields.io/badge/Storefront-sovereigngrid.app-5B9BD5?style=for-the-badge" alt="Sovereign Grid Storefront" /></a>
</p>

---

<p align="center">
  <img src="assets/03_hero_active_rough_cut.png" alt="Pared Studio v1.0.0 3-Zone Workspace" width="100%" />
</p>

<p align="center">
  <em>3-Zone Obsidian, Champagne &amp; Neon Pear studio workspace: <code>Skip Cuts: ON</code> preview monitor, interactive strikethrough script with inline <code>[B-Roll]</code> / <code>[Review]</code> markers, Neon Pear savings strip, NLE export card, and full-width audio waveform timeline.</em>
</p>

---

## 64-Second Live Walkthrough (1080p @ 60fps — RAW → Live Cut → PARED)

Watch the locked **Pared Studio v1.0.0** build process a real talking-head clip (`RAW 00:40` → `PARED 00:29`, **`27.3%` time saved**) end-to-end on Windows — 100% offline with zero cloud uploads:

<p align="center">
  <a href="https://raw.githubusercontent.com/SovereignGrid/Pared_Studio-public/main/assets/pared_studio_walkthrough.mp4" title="Watch Pared Studio v1.0.0 — 64s Live 60fps Walkthrough (MP4)">
    <img src="assets/walkthrough_email_thumb.jpg" alt="Watch Pared Studio v1.0.0 — 64-Second Live 1080p/60fps Walkthrough" width="88%" />
  </a>
</p>

<p align="center">
  <a href="https://raw.githubusercontent.com/SovereignGrid/Pared_Studio-public/main/assets/pared_studio_walkthrough.mp4"><strong>▶ Watch / Download Walkthrough MP4 (1080p @ 60fps · 10.07 MB)</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/SovereignGrid/Pared_Studio-public/blob/main/assets/pared_studio_walkthrough.mp4"><strong>View on GitHub</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="assets/walkthrough_poster.png"><strong>1080p Poster</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="assets/walkthrough_captions.vtt"><strong>WebVTT Captions (.vtt)</strong></a>
</p>

---

## Why Pared Studio?

Cloud SaaS rough-cut tools force creators to upload multi-gigabyte 4K recordings, wait on remote queues, surrender raw NDA footage to third-party servers, and pay recurring cloud compute fees for lossy exports. **Pared Studio v1.0.0** runs the entire rough-cut engine **100% locally on your Windows 10/11 PC**:

- **Zero Cloud Media Uploads & Zero Telemetry:** Your videos, extracted WAV audio, local transcripts, and exported timelines never leave your machine. Outbound network calls occur strictly during one-time Whisper model downloads or optional Pro license activation/validation.
- **Multi-Pass Intelligent Pruning:**
  - **Dead-Air Silence Gating:** Vectorized `np.cumsum` RMS energy detection removes awkward pauses while preserving natural `0.25s–0.55s` conversational breathing room (`Gentle`, `Balanced`, `Aggressive`, plus `Fine-Tune dB/ms` controls).
  - **Contextual Filler Filtering:** Captures `"um"`, `"uh"`, `"er"`, `"ah"`, `"you know"`, and `"i mean"` (while guarding lexical uses like *"looks like"* or *"like this"*) using a disfluency-preserving prompt and tuned Silero VAD.
  - **Repeated Bad-Take Detection + Rhetorical Emphasis Guards:** Prunes false starts, stutters, and botched retakes (`rapidfuzz` + LCS + explicit reset cues) while protecting intentional anaphoric parallelism, contrastive antithesis, and dramatic echoes.
  - **Phase 5C.5 Acoustic Boundary Hardening:** Noise-floor-adaptive Pass 1B onset/offset expansion prevents clipped consonant attacks (*"First,"*, *"Moving"*), and symmetric cut-adjacent padding suppression eliminates 100% of 2–5 frame orphan flash-frame slivers.
- **Spoken `[B-Roll]` & `[Review]` Timeline Markers:** Automatically inserts Blue cutaway cues and Warm Amber review checkpoints snapped strictly to kept video frames.
- **Non-Destructive NLE Sidecars & Zero-Drift MP4 Preview:** Exports kilobyte-scale DaVinci Resolve `.fcpxml` (`v1.10`/`v1.9`), Adobe Premiere Pro FCP7 `.xml` (`v4`/`v5`), and standalone H.264/AAC `.mp4` rough cuts using exact `fractions.Fraction` frame math and an `O(log K)` balanced BST FFmpeg pipeline (`+0.000ms` to `-0.008ms` cumulative A/V drift across 30+ min 4K timelines).
- **Crash-Proof Hardware Auto-Detection:** Ships ready out of the box with lightweight quantized CPU `int8` inference (`105.52 MB` installer) and probes NVIDIA CUDA 12 / cuDNN 9 inside an isolated child process before loading models—unlocking GPU acceleration safely without native DLL crashes.

<p align="center">
  <img src="assets/11_hardware_badges_offline.png" alt="100% Offline and Automatic CPU/GPU Detection Badges" width="88%" />
</p>

---

## Locked v1.0.0 Release Binary & Checksum Verification

This repository hosts the public documentation, technical whitepaper, verified hardware benchmarks, and cryptographic checksum manifest for the **locked v1.0.0 Windows release**:

| Artifact Field | Verified Locked Value |
| :--- | :--- |
| **Installer Filename** | `ParedStudio-Setup-v1.0.0-win64.exe` *([GitHub Releases](https://github.com/SovereignGrid/Pared_Studio-public/releases) or Polar.sh)* |
| **Release Version & Status** | `v1.0.0` · **LOCKED** (Windows 10 / 11 64-bit) |
| **Exact Byte Size** | `110,649,258` bytes (`105.52 MB`) |
| **SHA-256 Checksum** | `d42dcf30c808f7bd8dfac435516555013681acaf707752fa40c69411b1de42e8` |
| **Checksum Manifest** | [`SHA256SUMS.txt`](SHA256SUMS.txt) |
| **Packaging Format** | PyInstaller `--onedir` + Inno Setup 6 (`128 MB` LZMA2 solid) + Standalone FFmpeg 9.1 |

### Verify Checksum in Windows PowerShell Before Running

```powershell
Get-FileHash .\ParedStudio-Setup-v1.0.0-win64.exe -Algorithm SHA256
# Expected Hash: D42DCF30C808F7BD8DFAC435516555013681ACAF707752FA40C69411B1DE42E8
```

*(Or compare directly against [`SHA256SUMS.txt`](SHA256SUMS.txt). Exact case-insensitive match guarantees the installer is byte-for-byte authentic.)*

---

## Quick-Start Installation (Windows 10/11)

1. **Download & Verify:** Grab `ParedStudio-Setup-v1.0.0-win64.exe` from the [**Releases** tab](https://github.com/SovereignGrid/Pared_Studio-public/releases) (or your Polar.sh receipt) and verify its SHA-256 checksum above.
2. **Pass Windows SmartScreen:** Because v1.0.0 ships as a newly released standalone Windows installer, Windows Defender SmartScreen may display an unrecognized-app prompt on first launch—click **`More info` → `Run anyway`** after confirming the SHA-256 match.
3. **Install & Launch:** Complete the Inno Setup wizard (zero Python, Git, or FFmpeg installation required—standalone `ffmpeg.exe` & `ffprobe.exe` are bundled).
4. **First-Run Offline Speech Model:** Load any video clip (`MP4`, `MOV`, `MKV`, `AVI`, `WEBM`) and click **`✦ PARE MY CLIP`** (or open **`⚙ Settings → Download / Manage AI Models...`**). The recommended `small.en` model (~465 MB) downloads **once** directly into `%LOCALAPPDATA%\ParedStudio\models\` with **zero Windows symlinks**.
5. **Review & Export:** Toggle cuts visually in the interactive script or waveform (`Ctrl+Z` / `Ctrl+Y` undoable), preview smoothly with **`Skip Cuts: ON`**, and export directly to DaVinci Resolve (`.fcpxml`), Premiere Pro (`.xml`), or `Cleaned MP4 (.mp4)`.

<p align="center">
  <img src="assets/22_windows_smartscreen_guide.png" alt="Windows Defender SmartScreen 2-Step Guide" width="88%" />
</p>

<details>
<summary><strong>Preview First-Run Empty Workspace, Model Downloader, NLE Export Selector &amp; Output Proof</strong></summary>

<br/>

| Workspace &amp; First-Run Flow | Export Selector &amp; File Explorer Verification |
| :---: | :---: |
| <img src="assets/01_empty_load_state.png" alt="Empty Workspace State" width="100%" /><br/><sub>Empty launch canvas (`Free Trial`, `100% Offline`, `CPU Mode (int8)`).</sub> | <img src="assets/17_export_format_selector.png" alt="Export Format Selector" width="100%" /><br/><sub>One-click selector for DaVinci Resolve, Premiere Pro &amp; Cleaned MP4.</sub> |
| <img src="assets/10_first_run_model_download.png" alt="First-Run Model Download" width="100%" /><br/><sub>Zero-symlink streaming download directly to <code>%LOCALAPPDATA%\ParedStudio\models\</code>.</sub> | <img src="assets/19_explorer_pared_exports.png" alt="Explorer Export Proof" width="100%" /><br/><sub>Verified <code>.fcpxml</code> (3 KB), <code>.xml</code> (40 KB), and <code>.mp4</code> (8,360 KB) outputs.</sub> |

</details>

---

## Verified Phase 5C Hardware Benchmarks (30+ Min 4K &amp; 1080p)

Measured on a standard mobile workstation (**Intel Core i7-10750H 6c/12t**, **15.87 GB RAM**, **Windows 11**, safe **`CPU Mode (int8)`** fallback) using reproducible runner `tests/benchmark_longform.py`:

| Workload Scenario | Source Length &amp; Rate | Cuts / Kept Clips / Markers | FCPXML / Premiere XML | MP4 Render | Measured A/V Drift | Peak RAM (Py / FFmpeg) |
| :--- | :--- | :--- | ---: | ---: | ---: | ---: |
| **30m 4K 23.976fps NDF** | `30.5 min` (`43,920 f` · `01:00:00:00`) | `544` cuts · `431` clips · `21` markers | `22.3 ms` / `95.5 ms` | `235.3 s` *(Full)* | **`+0.000 ms`** (`0.0000f`) | `59.4 MB` / `1,178.5 MB` |
| **30m 4K 29.97fps DF** | `30.1 min` (`54,180 f` · `01:00:00;00`) | `536` cuts · `427` clips · `22` markers | `14.0 ms` / `95.7 ms` | `52.2 s` *(3m Cap)* | **`-0.008 ms`** (`0.0002f`) | `140.9 MB` / `1,172.3 MB` |
| **30m 1080p 60fps CFR** | `30.0 min` (`108,000 f`) | `528` cuts · `417` clips · `21` markers | `13.4 ms` / `93.0 ms` | `143.8 s` *(Full)* | **`+0.000 ms`** (`0.0000f`) | `113.1 MB` / `351.4 MB` |
| **30m 1080p VFR Source** | `34.2 min` (`49,248 f` · VFR flagged) | `568` cuts · `451` clips · `23` markers | `14.8 ms` / `102.0 ms` | `12.0 s` *(3m Cap)* | **`+0.000 ms`** (`0.0000f`) | `67.5 MB` / `339.7 MB` |

- **End-to-End Local AI Speech Throughput (`small.en`, CPU `int8`):** `15.52 s` wall-clock on a `68.67 s` talking-head clip (**`4.43×` faster than realtime** · RTF `0.226` · projected **~6.8 minutes** per 30-minute clip with zero GPU required).
- **30-Minute UI Scaling (`608` segments / `969` blocks):** `14.8 ms` script block construction (`~98×` faster after Phase 5C optimization), `69.1 ms` `Cuts Only` filter switch, `159.6 ms` `Ctrl+Z` undo, `296.8 MB` peak UI RAM, `0` teardown warnings.

Full telemetry tables and JSON records: [**Verified Benchmarks Report**](docs/benchmarks/VERIFIED_BENCHMARKS.md) · [**Structured Telemetry JSON**](docs/benchmarks/verified_benchmarks_v1.0.0.json).

---

## Technical Whitepaper &amp; Documentation Library

### Technical Whitepaper (v1.0.0)
- [**PARED_STUDIO_WHITEPAPER.pdf**](whitepaper/PARED_STUDIO_WHITEPAPER.pdf) *(Self-contained, 11-page clean white-background print-ready engineering whitepaper)*
- [**PARED_STUDIO_WHITEPAPER.md**](whitepaper/PARED_STUDIO_WHITEPAPER.md) *(Full Markdown edition with architecture diagram, algorithm specs, and benchmarks)*

### Bundled User &amp; Technical Guides (Included Offline Inside App via `⚙ Settings`)
| Guide | Description |
| :--- | :--- |
| [**Quick-Start Guide**](docs/QUICK_START_GUIDE.md) | 3-zone workspace tour, AI model selector table, presets, keyboard shortcuts &amp; export steps |
| [**NLE Import &amp; Verification Guide**](docs/NLE_IMPORT_GUIDE.md) | Step-by-step DaVinci Resolve `.fcpxml` &amp; Premiere Pro `.xml` checklists + Edit Index marker tip |
| [**VFR, 9:16 &amp; Timecode Guide**](docs/TROUBLESHOOTING_VFR_TIMECODE.md) | Fixing phone/OBS VFR drift, vertical 9:16 exports, SMPTE DF/NDF timecode &amp; `"Media Offline"` relinking |
| [**FAQ &amp; Troubleshooting**](docs/FAQ_AND_TROUBLESHOOTING.md) | Free Trial vs. Monthly/Lifetime tiers, USDT crypto keys, CUDA fallback diagnostics &amp; Windows tips |
| [**EULA &amp; Privacy Notice**](docs/EULA_AND_PRIVACY.md) | License grant, 3-device policy, zero-telemetry guarantees &amp; local `%LOCALAPPDATA%\ParedStudio\` audit |
| [**Third-Party Licenses**](docs/THIRD_PARTY_LICENSES.txt) | Standalone FFmpeg LGPL/GPL separate-process notice, PySide6, `faster-whisper`, CTranslate2 &amp; OSS notices |

---

## Licensing &amp; Plans (Zero-Server Polar.sh)

Pared Studio uses zero proprietary relay servers and requires no account login inside the app:

| Tier | Pricing *(Launch Special)* | Export Limit | Offline Entitlement &amp; Seats | Storefront / Checkout |
| :--- | :--- | :--- | :--- | :--- |
| **Free Trial** | `$0` built-in (no key needed) | First `3 minutes` (`180 s`) per export | 100% offline forever · Full analysis, editing &amp; preview | Included in installer |
| **Pro Monthly** | ~~`$19.99`~~ **`$14.99/mo`** | Unlimited | `14-day` offline grace window · Up to `3 PCs` | [Upgrade via Polar.sh](https://buy.polar.sh/polar_cl_eUqm7bby0frz2ryzfVlHlpX2uirPIKAUy1HWu0xcHPg) |
| **Pro Lifetime** | ~~`$149`~~ **`$129` one-time** | Unlimited | **Permanent offline activation** · Up to `3 PCs` | [Card Checkout](https://buy.polar.sh/polar_cl_tRb6oRlU9LIx3zo54FXo91ov3W6XDY2FUPsxN1SirSs) · [USDT TRC-20 Crypto](https://sovereigngrid.app/products/pared-studio?checkout=crypto) |

- **Product Page:** [https://sovereigngrid.app/products/pared-studio](https://sovereigngrid.app/products/pared-studio)
- **Public Releases & Verification Repo:** [https://github.com/SovereignGrid/Pared_Studio-public](https://github.com/SovereignGrid/Pared_Studio-public)
- **Self-Service Device Management:** [Polar Customer Portal (`sovereign-grid`)](https://polar.sh/sovereign-grid/portal) — or click **`Deactivate This PC`** directly inside Pared Studio.
- **Policies &amp; Support:** [Terms](https://sovereigngrid.app/legal/terms) · [Privacy](https://sovereigngrid.app/legal/privacy) · [Licensing Policy](https://sovereigngrid.app/legal/licensing) · [Contact](https://sovereigngrid.app/contact) · [`info@sovereigngrid.app`](mailto:info@sovereigngrid.app)

---

## License

Pared Studio is proprietary, closed-source commercial software. See [`LICENSE`](LICENSE) and [`docs/EULA_AND_PRIVACY.md`](docs/EULA_AND_PRIVACY.md) for full terms.

*© 2026 Sovereign Grid — Pared Studio v1.0.0*

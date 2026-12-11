# Pared Studio — Quick-Start Guide

**Pared Studio** turns messy, unedited talking-head recordings into tight, frame-accurate rough cuts in minutes—**100% offline** on your Windows PC. Your video never leaves your computer, and your original camera files are never modified.

> **Have a specific question or issue?** Check the [FAQ & Troubleshooting Guide](FAQ_AND_TROUBLESHOOTING.md) or the [NLE Import Guide (DaVinci Resolve & Premiere Pro)](NLE_IMPORT_GUIDE.md).

---

## Workspace at a Glance (The 3-Zone Studio)

Pared Studio is organized into three focused zones:
1. **Top Header Bar:** **`⚙`** Settings menu, **`Load Clip`**, **`Unload Clip`**, **`100% Offline`** badge, license tier pill (**`Free Trial`**, **`Pro Monthly`**, or **`Pro Lifetime`**), centered **PARED STUDIO** wordmark, hardware acceleration badge (`CPU Mode (int8)` or `GPU Accelerated`), and **`AI Model:`** selector.
2. **Middle Stage (Left / Right Split):**
   - **Left — Video Monitor & Transport:** Drag-and-drop canvas when empty, live rough-cut video monitor when loaded, **`Skip Cuts: ON`** toggle, and playback controls.
   - **Right — Creator Workspace:** Cut rule controls (**Strictness**, **Smart Cuts**, **Silence Cut**, **Padding**, **`✦ PARE MY CLIP`**), interactive **Script**, **Results** summary strip, and **Export** card.
3. **Bottom — Full-Width Audio Waveform Timeline:** Visualizes your audio peaks, red **Cut** blocks, blue **`◆ B-Roll`** & amber **`◆ Review`** markers, **`1.0x`–`8.0x`** zoom, and source clip metadata.

---

## Step 1: Load Your Clip

1. Drag and drop a video file directly onto **`"Drag & Drop your video here to begin"`** in the left monitor, **or** click **`Load Clip`** (in the top-left header or center of the monitor).
2. Supported formats: **`.mp4`**, **`.mov`**, **`.mkv`**, **`.avi`**, **`.webm`**, or a previously saved **`.cut_plan.json`** session.
3. Pared Studio inspects your clip's frame rate, resolution (including vertical `9:16` phone video), camera timecode, and audio layout in the background.

> **VFR Warning Banner:** If you see an amber **VFR** banner at the top of the video monitor (*"Variable Frame Rate detected — convert to Constant Frame Rate before final NLE import."*), your phone or screen recorder used Variable Frame Rate. Click **`VFR Guide`** right on the banner (or see [TROUBLESHOOTING_VFR_TIMECODE.md](TROUBLESHOOTING_VFR_TIMECODE.md)) before final NLE editing to prevent audio drift.

---

## Step 2: Pick an Offline AI Model

Use the **`AI Model:`** dropdown in the top-right header to choose the local speech model that fits your PC and language. Models download **once** into `%LOCALAPPDATA%\ParedStudio\models\` and run 100% offline thereafter.

### AI Model Comparison & Recommendations

| Model | Role Label in App | Language | Approx. Download | Speed vs. Accuracy | Best For |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`small.en`** *(Default CPU)* | `Recommended` | English only | ~465 MB | Fast & accurate | **Best everyday CPU choice** — strong speed and `"um"`/`"uh"` filler retention |
| **`tiny.en`** | `Fastest` | English only | ~75 MB | Ultra-fast / basic | Quick rough drafts or older/low-RAM CPUs |
| **`base.en`** | `Fast Draft` | English only | ~145 MB | Very fast / light | Lighter draft passes when speed matters more than transcript polish |
| **`medium.en`** | `High Accuracy (GPU)` | English only | ~1,500 MB (~1.5 GB) | Slower on CPU / sharp | **4 GB VRAM NVIDIA GPUs** (auto-recommended when CUDA is ready) or overnight CPU accuracy |
| **`large-v3-turbo`** | `Best Multi-Language (GPU)` | 90+ languages | ~1,600 MB (~1.6 GB) | Very fast on GPU | **6 GB+ VRAM NVIDIA GPUs** — near `large-v3` quality at high speed |
| **`large-v3`** | `Max Accuracy (GPU)` | 90+ languages | ~3,000 MB (~3.0 GB) | Heavyweight | **8 GB+ VRAM NVIDIA GPUs** when maximum multilingual precision is needed |
| **`small`** | `Multi-Language` | 90+ languages | ~465 MB | Fast & accurate | **Default CPU choice for non-English** or mixed-language videos |
| **`medium`** | `Multi-Language (GPU)` | 90+ languages | ~1,500 MB (~1.5 GB) | High accuracy | **4 GB VRAM NVIDIA GPUs** for non-English footage |

> **Why is `small.en` the default (and why are "distil" models omitted)?**
> Distilled models (such as `distil-medium.en`) are trained to clean up spoken text automatically, which causes them to silently swallow `"um"`, `"uh"`, and false starts before Pared Studio can flag them. Pared Studio intentionally pairs non-distilled models with a disfluency-preserving prompt so fillers and stumbles stay visible and accurately cut.

**Downloading or Managing Models Ahead of Time:**
- You don't have to pre-download anything—if you pick a model marked `(Download)`, clicking **`✦ PARE MY CLIP`** opens the model downloader automatically with a live progress bar and disk-space check.
- To pre-download or inspect a model anytime, open **`⚙ Settings → Download / Manage AI Models...`**.

---

## Step 3: Set Your Cut Rules

Before running (or before re-running), dial in your pacing in the top-right **Controls** card:

### 1. Strictness (`Gentle` / `Balanced` / `Aggressive`)
One click sets **Silence Cut**, **Padding**, filler depth, and retake sensitivity together:

| Preset | Silence Threshold & Min Pause | Speech Padding | Filler Words Cut | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **`Gentle`** | `-42 dB` · `1.50 s` min pause | `Roomy` (`150 ms`) | Pure hesitations (`um`, `uh`, `er`, `ah`, `hmm`) | Calm podcasts, storytelling, documentary pacing |
| **`Balanced`** *(Default)* | `-38 dB` · `1.15 s` min pause | `Natural` (`120 ms`) | Hesitations + `"you know"`, `"i mean"` crutches | **Everyday YouTube & talking-head tutorials** |
| **`Aggressive`** | `-35 dB` · `0.55 s` min pause | `Tight` (`80 ms`) | Above + clause-boundary `"basically"`, `"literally"`, `"actually"`, `"sort of"`, `"kind of"`, `"so yeah"` | Fast-paced Shorts, Reels, TikToks, high-energy edits |

### 2. Smart Cuts (`● Silences` · `● Fillers` · `● Bad Takes` · `● Markers`)
Click any chip to toggle that automatic pass on (`●`) or off (`○`):
- **`Silences`**: Removes long dead-air gaps while keeping natural breathing pauses (`0.25s–0.55s` comma breaths stay untouched).
- **`Fillers`**: Trims hesitation words (`"um"`, `"uh"`, etc.) cleanly at word boundaries.
- **`Bad Takes`**: Detects false starts, stumbles, and repeated attempts of the same sentence—keeping your clean final delivery (while protecting intentional rhetorical emphasis).
- **`Markers`**: Adds **`◆ B-Roll`** (blue) cues on topic shifts/visual callouts and **`◆ Review`** (amber) checkpoints on borderline takes or self-corrections.

### 3. Silence Cut & Padding (`Low / Med / High` · `Tight / Natural / Roomy`)
Mix and match independently from **Strictness** if you want, for example, `Balanced` bad-take rules with `High` silence cutting or `Roomy` padding.

### 4. When to Open `Fine-Tune (dB / ms) ▸`
Leave it collapsed for most videos. Click **`Fine-Tune (dB / ms) ▸`** when your room noise or speaking style needs manual control:
- **Silence Threshold (`-60` to `-20 dB`)**: Anything quieter than this dB level counts as silence. *Raise toward `-32 dB` if AC hum or room noise keeps silences from being cut; lower toward `-46 dB` if soft whispers are getting clipped.*
- **Min Silence Length (`0.25 s` to `3.00 s`)**: Pauses shorter than this stay untouched so your natural cadence stays intact.
- **Speech Padding (`0 ms` to `300 ms`)**: Extra breathing room left before and after every word next to a cut so consonants never sound clipped.

---

## Step 4: Pare & Review

1. Click **`✦ PARE MY CLIP`**. A thin progress bar appears right below the button while Pared Studio extracts audio, transcribes locally, and snaps cuts to exact video frames.
   - Need to change settings and try again? Adjust any control and click **`↻ RE-RUN PARE MY CLIP`**.
   - Click **`Cancel`** anytime to stop cleanly with zero leftover background processes.
2. **Review the Interactive Script:**
   - **Warm Ivory text** = Kept speech.
   - **Muted pause chips (`‖ 2.0s pause`)** = Cut silence.
   - **Red strikethrough text (`Filler` / `Bad Take`)** = Cut filler or discarded retake.
   - **Single-click** any red cut, pause chip, or kept line to flip it between **Cut** and **Kept** immediately.
   - **Double-click** any line (or click its **`▶`** button) to jump the video monitor there and play.
   - Use the **Script Toolbar** to filter **`All`**, **`Cuts Only`**, or **`Markers`**, and use **`↶ Undo` (`Ctrl+Z`)** / **`↷ Redo` (`Ctrl+Y` or `Ctrl+Shift+Z`)** freely. Your edits auto-save continuously.
3. **Inspect Markers (`◆ B-Roll` & `◆ Review`):**
   - Click inline **`[B-Roll]`** (blue) or **`[Review]`** (amber) pills in the script—or hover/click the **`◆`** diamonds along the bottom waveform ruler—to inspect the cue note and jump straight to that frame.
4. **Preview Your Rough Cut & Use the Waveform:**
   - Keep **`Skip Cuts: ON`** in the monitor transport bar and press **`Space`** to play/pause—playback automatically jumps past every active cut so you hear the tightened edit live. Toggle **`Skip Cuts: OFF`** anytime to compare against the raw recording.
   - On the bottom **Waveform**, **Left-Click** or drag to scrub, **`Shift+Click`** or **`Right-Click`** anywhere on a cut/segment to flip it Keep/Cut, and use the **`Zoom`** slider (`1.0x`–`8.0x`) for tight inspection.

### Keyboard & Mouse Shortcuts Cheat Sheet

| Action | Shortcut / Gesture |
| :--- | :--- |
| Play / Pause rough-cut preview | **`Space`** |
| Undo last cut toggle | **`Ctrl+Z`** |
| Redo cut toggle | **`Ctrl+Y`** or **`Ctrl+Shift+Z`** |
| Flip any cut or kept line in Script | **Single-Click** the row / chip |
| Jump & play a Script line | **Double-Click** the row (or click **`▶`**) |
| Scrub Waveform / jump to Marker | **Left-Click** / drag (click **`◆`** to snap to marker) |
| Flip cut directly on Waveform | **`Shift+Click`** or **`Right-Click`** |

---

## Step 5: Export & Unload

1. Check the **Results** strip to see your before/after runtime and time saved (click **`Copy`** to copy a shareable summary).
2. In the **Export** card at the bottom-right, pick your **`Format:`**:
   - **`DaVinci Resolve (.fcpxml)`** — Lossless timeline XML with zero re-encoding, exact frame alignment, and `[B-Roll]` / `[Review]` markers.
   - **`Premiere Pro (.xml)`** — FCP7 XML sequence with linked mono/stereo audio tracks and colored sequence markers.
   - **`Cleaned MP4 (.mp4)`** — Quick standalone H.264/AAC rough-cut video with 12 ms audio micro-fades for instant sharing or review.
3. Click **`Export`**, choose where to save, and click **`Open Folder`** on the confirmation banner to reveal your exported file.
   - *Note:* If all frames are marked as cut, **`Export`** stays disabled until you keep at least one segment.
4. For step-by-step NLE import checklists (including Resolve's **Edit Index** marker tip), see [NLE_IMPORT_GUIDE.md](NLE_IMPORT_GUIDE.md) or open **`⚙ Settings → NLE Import Guide`**.
5. Ready for your next video? Click **`Unload Clip`** in the top-left header to clear the monitor, script, waveform, and stats cleanly.

---

## Useful **`⚙ Settings`** Menu Tools

- **`Download / Manage AI Models...`** — Pre-download or verify local Whisper models.
- **`Load Session (.cut_plan.json)...`** / **`Save Session (.cut_plan.json)...`** — Reopen or share a saved review session.
- **`Open Logs Folder`** — Opens `%LOCALAPPDATA%\ParedStudio\logs\` (`pared_studio.log`) for troubleshooting.
- **`Copy Diagnostics`** — Copies your OS, hardware probe result, active model, and log path to the clipboard.
- **`Quick-Start Guide`** / **`NLE Import Guide`** / **`VFR & Timecode Guide`** / **`FAQ & Troubleshooting`** / **`EULA & Privacy`** / **`Third-Party Licenses`** — Opens Pared Studio's built-in dark Help Viewer right inside the app.

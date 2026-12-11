# Pared Studio — FAQ & Troubleshooting Guide

Plain-English answers to common questions about privacy, AI models, cut accuracy, NLE markers, VFR footage, and Windows troubleshooting.

> **New to Pared Studio?** Start with the [Quick-Start Guide](QUICK_START_GUIDE.md).
> **Importing into Resolve or Premiere?** See the [NLE Import Guide](NLE_IMPORT_GUIDE.md).
> **Privacy & License Terms:** See [EULA & Privacy Notice](EULA_AND_PRIVACY.md) and [Third-Party Licenses](THIRD_PARTY_LICENSES.txt).

---

## 1. Licensing, Free Trial, Pro Tiers & Devices

### What is included in the Free Trial?
Pared Studio launches in **Free Trial** mode with **no account or license key required**:
- **Full offline analysis, interactive script editing, waveform review, and `Skip Cuts: ON` preview** on clips of any length (including 30+ minute 4K recordings).
- **Exports (`.fcpxml`, `.xml`, and `.mp4`) are cleanly capped at the first 3 minutes (180 seconds)** of your rough-cut timeline, aligned strictly to integer video frames with zero corruption or sync drift.
- Upgrading to **Pro Monthly** or **Pro Lifetime** unlocks unlimited export duration immediately.

### What is the difference between Monthly Pro and Lifetime Pro?
| Tier | Launch Special Price | Export Limit | Offline Behavior | Device Limit |
| :--- | :--- | :--- | :--- | :--- |
| **Free Trial** | `$0` (built-in) | First 3 minutes (`180s`) | 100% offline forever | Unlimited |
| **Pro Monthly** | `~~$19.99~~ $14.99/mo` | Unlimited | **14-day offline grace window** between silent online checks | Up to **3 PCs** |
| **Pro Lifetime** | `~~$149~~ $129` one-time | Unlimited | **Permanent offline activation** once validated | Up to **3 PCs** |

- **Monthly Pro Offline Grace & Clock-Rollback Protection:** After activating on a PC, Pared Studio caches a signed local validation record in `%LOCALAPPDATA%\ParedStudio\license\`. You can edit and export completely offline for up to **14 days** between automatic silent checks with Polar.sh. Hover over the **`Pro Monthly`** pill in the top-left header to see your remaining offline grace days. To protect subscription integrity, rolling the Windows system clock backward invalidates the offline grace cache until the clock is restored and re-validated online.
- **Lifetime Pro Permanent Offline Activation:** Once activated online once, a Lifetime Pro license stays permanently active on that PC—even if the machine never connects to the internet again.

### Can I pay with crypto (USDT TRC-20)? What key format will I receive?
**Yes.** You can purchase **Pared Studio Pro (Lifetime — `$129`)** with **USDT (TRC-20)** via Sovereign Grid's standalone crypto checkout:
- **Crypto Checkout:** [https://sovereigngrid.app/products/pared-studio?checkout=crypto](https://sovereigngrid.app/products/pared-studio?checkout=crypto)

Crypto purchases dispense a **genuine Polar.sh Lifetime license key** that activates directly inside Pared Studio just like a card purchase:
- **Monthly keys** use a `PARED-...` prefix format.
- **Lifetime keys** (both card and USDT TRC-20 crypto) use a standard **raw UUID format** (e.g., `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`) without a `PARED-` prefix.
- Paste either format directly into the **License Key** dialog (click the top-left license pill) and click **Activate Key**—Pared Studio detects Monthly vs. Lifetime automatically from Polar.sh.

### How does the 3-device limit work, and how do I move my license to a new PC?
Both **Pro Monthly** and **Pro Lifetime** allow up to **3 active PCs** simultaneously. To free up a seat when upgrading or replacing a computer:
1. **Inside Pared Studio (Fastest):** Click your **`Pro Monthly`** or **`Pro Lifetime`** pill in the top-left header and click **Deactivate This PC**. Your seat is released immediately and the app reverts cleanly to Free Trial.
2. **Self-Service Polar Customer Portal (if a PC died or was wiped):** Sign in at [https://polar.sh/sovereign-grid/portal](https://polar.sh/sovereign-grid/portal) to view and deactivate any active device seat at any time.

---

## 2. Privacy, Offline Operation & Local Files

### Does Pared Studio upload my video or audio to the cloud?
**No.** Pared Studio runs **100% locally** on your Windows PC. Speech transcription (`faster-whisper`), silence analysis, bad-take detection, rough-cut preview, and `.fcpxml` / `.xml` / `.mp4` exports never send your media or transcripts to any server.

The only times Pared Studio uses the internet are:
- Downloading a local Whisper speech model once (via Hugging Face when you confirm a download in the Model Download dialog).
- Activating, validating, or deactivating a Pro license key directly with Polar.sh's public Customer Portal API (`api.polar.sh`).

### Where does Pared Studio store models, auto-saved sessions, license cache, and logs?
All per-user local data lives inside `%LOCALAPPDATA%\ParedStudio\` (you can paste `%LOCALAPPDATA%\ParedStudio` into Windows File Explorer's address bar):

| Folder | What's Inside | Notes |
| :--- | :--- | :--- |
| `%LOCALAPPDATA%\ParedStudio\models\` | Downloaded `faster-whisper` models | Stored directly without Windows symlinks (no admin rights needed) |
| `%LOCALAPPDATA%\ParedStudio\session\` | `<clip>_autosave.cut_plan.json` and `<clip>_16k.wav` | Powers instant session restore and stutter-free WAV-driven preview |
| `%LOCALAPPDATA%\ParedStudio\license\` | Signed `license.json` cache | Stores offline activation & grace-period state |
| `%LOCALAPPDATA%\ParedStudio\logs\` | `pared_studio.log` (rotating up to 5 backups) | Opens directly via **`⚙ Settings → Open Logs Folder`** |

---

## 3. AI Models & Hardware (CPU vs. NVIDIA GPU)

### Which AI model should I choose?
- **Most Windows PCs (CPU Mode, English):** Stick with **`small.en`** (`Recommended`, ~465 MB). It hits the sweet spot between speed, transcript accuracy, and keeping `"um"`/`"uh"` filler words intact.
- **Older / slower CPU (English):** Try **`tiny.en`** (~75 MB) or **`base.en`** (~145 MB) for faster drafts.
- **4 GB VRAM NVIDIA GPU (English):** **`medium.en`** (~1.5 GB) is auto-recommended when GPU acceleration is active.
- **6 GB+ VRAM NVIDIA GPU:** **`large-v3-turbo`** (~1.6 GB) gives top-tier speed and multilingual support; **8 GB+ VRAM** GPUs can also run **`large-v3`** (~3.0 GB).
- **Non-English or multilingual videos:** Choose **`small`** (CPU), **`medium`** (4 GB GPU), **`large-v3-turbo`** (6 GB+ GPU), or **`large-v3`** (8 GB+ GPU)—models without `.en` support 90+ languages.

> **Why aren't distilled models like `distil-medium.en` in the dropdown?**
> Distilled Whisper models are trained to smooth out speech and often omit `"um"`/`"uh"` fillers and brief false starts. Keeping full (non-distilled) models ensures Pared Studio actually detects and cuts those fillers.

### I have an NVIDIA GPU — why does the top-right badge say `CPU Mode (int8)`?
Before loading AI models, Pared Studio safely tests NVIDIA **CUDA 12** and **cuDNN 9** DLLs (`cublas64_12.dll`, `cublasLt64_12.dll`, `cudnn64_9.dll`, `cudnn_ops64_9.dll`, `cudnn_cnn64_9.dll`) inside an isolated background subprocess so missing or mismatched GPU libraries can never crash the app.

If your PC has an NVIDIA GPU driver installed **without** the separate CUDA 12 / cuDNN 9 runtime libraries, Pared Studio automatically falls back to **`CPU Mode (int8)`**, which still runs reliably (typically ~15–25 seconds for a 1-minute clip using `small.en`). Hover over the **`CPU Mode (int8)`** badge in the top-right header—or click **`⚙ Settings → Copy Diagnostics`**—to see the exact `Fallback Reason`.

---

## 4. Cut Quality: Over-Cutting vs. Missed Cuts

### My `"um"` / `"uh"` filler words or false starts were missed
1. **Check Smart Cuts:** Make sure **`● Fillers`** and **`● Bad Takes`** are both enabled (solid dot `●`, not `○`) in the Controls card.
2. **Step up Strictness:** Switch from **`Gentle`** to **`Balanced`** (adds `"you know"` / `"i mean"`) or **`Aggressive`** (adds `"basically"`, `"literally"`, `"actually"`, `"sort of"`, `"kind of"`, `"so yeah"` and lowers retake similarity thresholds).
3. **Check your model:** Avoid `tiny.en` for heavy filler cleanup; **`small.en`** or **`medium.en`** catches disfluencies much more reliably.

### Natural pauses or word endings feel clipped
1. **Increase Padding:** Click **`Roomy`** (`150 ms`) next to **`PADDING`** (or switch Strictness to **`Gentle`**).
2. **Raise Min Silence Length:** Open **`Fine-Tune (dB / ms) ▸`** and slide **Min Silence Length** up (e.g., `1.30 s`–`1.80 s`) so quick conversational breaths stay untouched.
3. **Manual Override:** Single-click any cut chip or struck-out word in the **Script** (or **`Shift+Click`** / **`Right-Click`** on the **Waveform**) to restore it immediately—non-destructive and `Ctrl+Z` undoable.

### Room noise (AC, fan, hum) keeps silences from being cut
- Open **`Fine-Tune (dB / ms) ▸`** and raise **Silence Threshold** slightly toward **`-32 dB`** or **`-30 dB`**, then click **`↻ RE-RUN PARE MY CLIP`**.
- Conversely, if soft speech tails are treated as dead air, lower **Silence Threshold** toward **`-44 dB`**.

### An intentional dramatic repetition was cut as a Bad Take
- Pared Studio includes guards for rhythmic emphasis, contrast lines, and intensifiers—but if a creative repeat is still flagged, **single-click** the struck-out segment in the **Script** to mark it **`Kept`**, or try **`Gentle`** Strictness before clicking **`↻ RE-RUN PARE MY CLIP`**.

---

## 5. Markers (`◆ B-Roll` & `◆ Review`) in Resolve & Premiere

### What do the blue and amber markers mean?
- **`◆ B-Roll` (Steel Blue):** Topic transitions, numbered steps, or visual cutaway moments where B-roll works well.
- **`◆ Review` (Warm Amber):** Spoken hesitations, self-corrections, or borderline retakes worth a quick second look.

### Why do all markers look Blue in DaVinci Resolve?
DaVinci Resolve's FCPXML importer historically maps imported FCPXML `<marker>` elements to default **Blue** on the timeline ruler (even when `completed="0"` is set on `[Review]` markers). Both marker types are still preserved with **`[B-Roll]`** and **`[Review]`** prefixes!

**Fastest way to filter markers in DaVinci Resolve:**
1. Open the **Edit** page and click **Edit Index** (top-left toolbar).
2. Click the **`...`** menu in the Edit Index header → **Show Markers → All**.
3. Type **`[Review]`** or **`[B-Roll]`** in the Edit Index search box to jump straight to every checkpoint. *(You can also batch-recolor filtered `[Review]` markers to Yellow right inside Resolve.)*

For full DaVinci Resolve and Adobe Premiere Pro checklists (Premiere displays Blue and Yellow colors natively), see [NLE_IMPORT_GUIDE.md](NLE_IMPORT_GUIDE.md).

---

## 6. VFR (Variable Frame Rate) & Timecode Warnings

### I see a yellow/amber `VFR` banner — what should I do?
Phone recordings (iPhone/Android) and some OBS/screen captures save **Variable Frame Rate (VFR)** files. Because audio runs at a constant sample rate while video frames drop or stretch, VFR clips often drift out of sync in DaVinci Resolve and Premiere Pro.

Convert the file to **Constant Frame Rate (CFR)** *before* running your final edit and export. Click **`VFR Guide`** on the banner or follow the exact one-line PowerShell `ffmpeg` / HandBrake / OBS steps in [TROUBLESHOOTING_VFR_TIMECODE.md](TROUBLESHOOTING_VFR_TIMECODE.md).

### My NLE says `"Media Offline"` after importing `.fcpxml` or `.xml`
- Ensure you haven't moved, renamed, or unplugged the drive containing your original video after running Pared Studio.
- Need to relink after moving a folder or changing a USB drive letter? Follow Section 4 of [TROUBLESHOOTING_VFR_TIMECODE.md](TROUBLESHOOTING_VFR_TIMECODE.md#4-fixing-media-offline--windows-path-relinking).

---

## 7. Common Windows Issues & Diagnostics

### Playback stutters or audio doesn't play in the preview monitor
- When you analyze a clip, Pared Studio extracts a lightweight 16kHz WAV into `%LOCALAPPDATA%\ParedStudio\session\` and drives rough-cut playback from that WAV buffer to avoid 4K H.264/HEVC keyframe seek stutter.
- If you opened a standalone `.cut_plan.json` without its cached WAV, preview falls back to direct video playback (which can seek slightly slower on heavy 4K HEVC clips). Click **`↻ RE-RUN PARE MY CLIP`** with the original video accessible to regenerate the session WAV.
- Check the **`Vol` / `Muted`** button and volume slider on the right side of the monitor transport bar.

### Re-analyzing fails or mentions a locked `.wav` / permission error
- On Windows, antivirus real-time scanners or an active media handle can briefly lock `%LOCALAPPDATA%\ParedStudio\session\<clip>_16k.wav` (`WinError 5` / `WinError 32`).
- Pared Studio automatically detaches its preview audio handle before analysis, retries transient locks, and falls back to a unique sibling `.wav` filename if needed. If another app (like Audacity or Media Player) has that `.wav` open, close it and re-run.

### The `Export` button and `Format:` dropdown are disabled
- Either no clip has been analyzed yet, **or every segment is currently cut** (`kept_frames == 0`, Empty-Timeline Guard). Click at least one cut segment in the **Script** (or **`Shift+Click`** on the **Waveform**) to restore it to **Kept**, and **`Export`** enables immediately.

### Windows Defender or SmartScreen flags the app / installer
- Unsigned or newly released desktop builds can occasionally trigger Windows Defender SmartScreen warnings until code-signing reputation builds up. Check the release checksum / publisher details, or add a folder exclusion if your local antivirus quarantines an asset.

### How do I share logs & system info for support?
1. Click **`⚙ Settings → Copy Diagnostics`** to copy your app version, Windows build, hardware acceleration probe (`CPU Mode` vs. `GPU Accelerated` + fallback reason), active Whisper model, Strictness preset, and log file path to your clipboard.
2. Click **`⚙ Settings → Open Logs Folder`** and attach **`pared_studio.log`** (inside `%LOCALAPPDATA%\ParedStudio\logs\`) if requested.
3. Reach out anytime at [info@sovereigngrid.app](mailto:info@sovereigngrid.app) or [https://sovereigngrid.app/contact](https://sovereigngrid.app/contact).

# Pared Studio — Troubleshooting VFR, Vertical 9:16, Timecode & Media Relinking

This guide covers the four most common Windows NLE gotchas when working with camera, phone, and screen-recorded talking-head footage—and how Pared Studio handles each one.

---

## 1. Variable Frame Rate (VFR) Footage (OBS, iPhone, Android, Screen Recorders)

### Why VFR Drifts in NLEs
Smartphones (iPhone/Android), screen recorders, and misconfigured OBS recordings often save **Variable Frame Rate (VFR)** video, dropping or stretching frame intervals whenever lighting or CPU load changes. Audio, however, runs on a steady sample clock (e.g., `48000 Hz`). When DaVinci Resolve or Premiere Pro places a VFR clip onto a fixed Constant Frame Rate (CFR) timeline, video and audio gradually drift apart—often by several frames or full seconds over a 10–30 minute video.

### How Pared Studio Detects & Flags VFR
Pared Studio's `core/media_probe.py` inspects `r_frame_rate` (nominal stream rate) and `avg_frame_rate` (actual average rate) via `ffprobe` and sets `is_vfr = True` (triggering Pared Studio's VFR warning) if either condition is true:
1. **Relative divergence > `0.5%`** (`VFR_RELATIVE_TOLERANCE = 0.005`):
   `abs(r_frame_rate - avg_frame_rate) / max(r_frame_rate, avg_frame_rate) > 0.005`
   *(Example: `29.4fps` average vs `30fps` nominal is a `2.0%` divergence and is flagged as VFR, while tiny container rounding jitter on true CFR files is ignored.)*
2. **Container timebase clock > `240fps`** (`MAX_SANE_CFR_FPS = 240`): Containers like MKV/WebM sometimes report `r_frame_rate` as `1000/1` or `90000/1` on VFR captures while `avg_frame_rate <= 240fps`.

You can check any file directly from Windows PowerShell in the Pared Studio workspace:
```powershell
.\.venv\Scripts\python.exe -m core.media_probe "C:\Videos\recording.mp4"
```
Look at `"is_vfr"`, `"r_frame_rate"`, and `"avg_frame_rate"` in the JSON output.

> **Important:** Always transcode VFR footage to CFR **before** analyzing it in Pared Studio and importing into Resolve or Premiere, so Pared Studio and your NLE share the exact same constant frame grid.

### Fix Option A: Transcode VFR → CFR via Windows PowerShell (`ffmpeg`)

> **FFmpeg Flag Note:** Modern FFmpeg builds (FFmpeg 5.1+ / 9.1+) use `-fps_mode cfr` (replacing the deprecated `-vsync cfr`). Replace `30000/1001` below with your desired constant rate (`24000/1001` for `23.976`, `25` for `25`, `30000/1001` for `29.97`, `30` for `30`, `60000/1001` for `59.94`, or `60` for `60`).

**H.264 CFR `.mp4` (Fast, compact, high quality):**
```powershell
ffmpeg -i "C:\Videos\input_vfr.mp4" -c:v libx264 -preset fast -crf 16 -pix_fmt yuv420p -r 30000/1001 -fps_mode cfr -c:a aac -b:a 256k -ar 48000 -movflags +faststart "C:\Videos\input_cfr.mp4"
```

**Optional Edit-Friendly Intermediate (DNxHR HQ or ProRes 422 `.mov` — larger files, butter-smooth timeline scrubbing in Resolve & Premiere):**
```powershell
# DNxHR HQ (8-bit 4:2:2 — ideal on Windows)
ffmpeg -i "C:\Videos\input_vfr.mp4" -c:v dnxhd -profile:v dnxhr_hq -pix_fmt yuv422p -r 30000/1001 -fps_mode cfr -c:a pcm_s16le -ar 48000 "C:\Videos\input_cfr_dnxhr.mov"

# Or ProRes 422 Standard
ffmpeg -i "C:\Videos\input_vfr.mp4" -c:v prores_ks -profile:v 2 -pix_fmt yuv422p10le -r 30000/1001 -fps_mode cfr -c:a pcm_s16le -ar 48000 "C:\Videos\input_cfr_prores.mov"
```

### Fix Option B: HandBrake (GUI Alternative)
1. Open **HandBrake** and load your VFR video.
2. Go to the **Video** tab.
3. Set **Framerate (FPS)** to match your target rate (e.g., `30`, `29.97`, or `60`).
4. Select the **Constant Framerate** radio button *(never Peak Framerate / Variable Framerate)*.
5. Under **Audio**, keep `48 kHz` sample rate, then click **Start Encode**.

### Fix Option C: OBS Studio Settings for True CFR Recording
To avoid VFR on future recordings in **OBS Studio**:
1. **Settings → Video:** Set **Common FPS Values** (e.g., `30` or `60`) or **Integer FPS Value**.
2. **Settings → Output (Output Mode: Advanced → Recording):**
   - Use a hardware encoder (`NVIDIA NVENC H.264` or `HEVC`) with **CBR** or **CQP** (e.g., `CQP 16–20`) rather than heavy lossless/CPU presets that stall frames.
   - Record to **Matroska Video (`.mkv`)** and enable **Automatically remux to mp4** under **Settings → Advanced → Recording** (or remux manually via *File → Remux Recordings*).
3. Open **Docks → Stats** while recording and confirm **Frames missed due to rendering lag** and **Skipped frames due to encoding lag** stay near `0.0%` (dropped frames under heavy GPU load can still produce VFR timestamps).

---

## 2. Rotated 9:16 Vertical Phone Footage (Shorts / Reels / TikTok)

### How Smartphone Rotation Metadata Works
iPhone and Android cameras frequently store vertical video pixels sideways (e.g., `1920x1080` or `3840x2160` coded dimensions) alongside a **Display Matrix** rotation tag (`-90°`, `90°`, `270°` in `side_data_list`) or legacy `tags.rotate` metadata.

### How Pared Studio Exports Vertical 9:16 Timelines
- `core/media_probe.py` reads `side_data_list` Display Matrix rotation first (converting FFprobe's counter-clockwise angle via `(-round(raw_ccw)) % 360`) and falls back to `tags.rotate`, normalizing `rotation` to `0`, `90`, `180`, or `270`.
- `MediaInfo.display_width` and `MediaInfo.display_height` automatically swap `width` and `height` whenever `rotation` is `90°` or `270°`.
- Both `exporters/fcpxml_exporter.py` and `exporters/premiere_xml_exporter.py` write `display_width × display_height` (such as **`1080x1920`** or **`2160x3840`**) directly into the sequence format, so your NLE creates a vertical 9:16 sequence instead of cropping or boxing inside a 16:9 frame.

### Quick NLE Resolution Checks
- **DaVinci Resolve:** Open **Timeline Settings** (right-click timeline → *Timelines → Timeline Settings*) and confirm **Timeline Resolution** is **`1080 x 1920`** (or **`2160 x 3840`**) with **Use vertical resolution** checked.
- **Adobe Premiere Pro:** Open **Sequence → Sequence Settings...** and confirm **Frame Size** is **`1080` horizontal × `1920` vertical** (or **`2160 × 3840`**) with **Pixel Aspect Ratio: Square Pixels (1.0)**. If an unusual clip displays sideways, right-click the clip in the Project panel → **Modify → Interpret Footage...** or set **Effect Controls → Motion → Rotation** as needed.

---

## 3. Non-Zero Camera Start Timecodes (`01:00:00:00` NDF / `01:00:00;00` DF)

### Why Cameras Embed `tmcd` Offsets
Cinema cameras, Sony/Canon/Fujifilm mirrorless bodies, and external recorders commonly start each clip at **`01:00:00:00`** (or Time-of-Day / Free-Run timecode) inside a dedicated QuickTime/MP4 **`tmcd`** data stream or `tags.timecode` metadata instead of `00:00:00:00`.

### How Pared Studio Preserves DF (`;`) vs NDF (`:`) Offsets
- `core/media_probe.py` extracts SMPTE timecode in priority order: (1) dedicated `tmcd` / `data` stream tags, (2) video stream `tags.timecode`, (3) container `format.tags.timecode` (falling back to non-zero `start_time` if no SMPTE timecode tag is present).
- `exporters/timeline_math.py` detects **Drop-Frame (`;`)** vs **Non-Drop-Frame (`:`)** (`drop_frame=True` when `;` is present on `29.97` / `59.94` NTSC rates) and converts SMPTE strings into exact integer frame offsets via `smpte_timecode_to_frames()`.
- **DaVinci Resolve `.fcpxml`:** Writes the embedded source start timecode on `<asset start="...">`, adds `source_tc_start_frame` to every `<asset-clip start="...">`, and sets `tcFormat="DF"` or `"NDF"` while keeping the rough-cut sequence starting cleanly at `tcStart="0s"`.
- **Premiere Pro `.xml`:** Preserves `<timecode>` (`<string>`, `<frame>`, and `<displayformat>` `DF`/`NDF`) inside `<file id="file-1">` while emitting 0-based `<in>`/`<out>` frame indices on each `<clipitem>` as required by FCP7 `xmeml`.

### Resolving Extent / Timecode Warnings in Resolve & Premiere
If you encounter a **"Clip extent does not match"** or **"Timecode mismatch"** warning:
1. **Analyze the exact media file you plan to edit:** Do not run Pared Studio on an original file and then point your NLE at a re-encoded copy whose `tmcd` stream was stripped (for example, an FFmpeg CFR transcode resets timecode to `00:00:00:00` unless `-timecode HH:MM:SS:FF` is explicitly passed). If you transcode VFR → CFR, run Pared Studio on the **new CFR file**.
2. **Check Resolve Clip Attributes:** In DaVinci Resolve, if you intentionally swapped to a proxy/derivative with a different start timecode, right-click the clip in the **Media Pool** → **Clip Attributes... → Timecode** to inspect or match the **Start TC**.
3. **Check Premiere Modify Timecode:** In Premiere Pro, right-click the master clip in the **Project** panel → **Modify → Timecode...** if you need to inspect or align the source clip's start timecode after relinking to a re-encoded file.

---

## 4. Fixing `"Media Offline"` & Windows Path Relinking

### Why Clips Go Offline
- You **moved or renamed** the source video file or its parent folder after exporting `.fcpxml` / `.xml`.
- An external USB drive or SD card mounted under a **different Windows drive letter** (e.g., `E:\` became `F:\`).
- A network **UNC share** (`\\Server\Share\...`) is disconnected or unreachable.

### How Pared Studio Formats Windows Paths (`file:///C:/...`)
Pared Studio's `exporters/timeline_math.py` (`path_to_file_uri`) converts local Windows paths into RFC 8089-compliant URIs specifically formatted for DaVinci Resolve and Premiere Pro on Windows:
- Local drive paths become **`file:///C:/Folder/Video.mp4`** with the drive letter uppercased and the drive colon (`C:`) kept **unencoded** (encoding `C:` as `C%3A` breaks Windows NLE auto-relinking).
- Spaces (`%20`), `#` (`%23`), `%` (`%25`), `&` (`%26`), parentheses, and non-ASCII/Unicode characters are percent-encoded, and XML reserved characters are properly entity-escaped.
- Network UNC paths (`\\server\share\dir\video.mp4`) are encoded as `file://server/share/dir/video.mp4`.

As long as the file remains at the original Windows path, special characters and spaces relink automatically with zero manual intervention.

### Relinking Offline Media in DaVinci Resolve
1. In the **Media Pool** (or Edit page), locate the offline clip(s) showing red `"Media Offline"`.
2. Right-click the offline clip(s) → select **`Relink Selected Clips...`** (or click the **Relink Media** chain-link icon in the top-left of the Media Pool).
3. Select the folder containing your source media and click **OK** (Resolve scans subfolders automatically and relinks by filename/timecode).
4. **If only a drive letter or parent folder changed:** Right-click the offline clip(s) → select **`Change Source Folder...`**, enter the old path prefix (e.g., `E:\Shoots`) and the new path prefix (e.g., `F:\Shoots`), and click **Change**.

### Relinking Offline Media in Adobe Premiere Pro
1. If the **Link Media** dialog pops up automatically during `.xml` import or project load, click **Locate...**. Otherwise, right-click the offline clip in the **Project** panel (or Timeline) → select **`Link Media...`**.
2. In the **Link Media** / **Locate File** dialog:
   - Check **Display Only Exact Name Matches** (if the filename did not change).
   - Browse to the source file's new folder or drive letter.
3. Select the matching video file and click **OK**. Because Pared Studio links every clipitem to a single shared `<file id="file-1">` master clip, relinking once immediately brings every cut in the sequence back online.

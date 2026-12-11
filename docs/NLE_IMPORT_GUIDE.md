# Pared Studio — NLE Import & Verification Guide (DaVinci Resolve & Premiere Pro)

Pared Studio generates **100% non-destructive** rough-cut exports. Your original camera files are never modified, overwritten, or re-encoded when exporting an NLE timeline.

---

## 1. Overview of Pared Studio Export Formats

| Export File | Target App | How It Works | What It Preserves |
| :--- | :--- | :--- | :--- |
| **`*_roughcut.fcpxml`** | **DaVinci Resolve** (Free & Studio) | FCPXML **v1.10** (default; or v1.9 via `--version 1.9`) linking directly to your source file via RFC-compliant `file:///C:/...` URI | Exact rational `frameDuration` (e.g., `1001/30000s`), `display_width × display_height` (including 9:16 vertical phone video), embedded camera timecode (`DF`/`NDF`), `mono`/`stereo` audio layout, and `[B-Roll]` / `[Review]` markers inside `<asset-clip>` |
| **`*_roughcut.xml`** | **Adobe Premiere Pro** | Final Cut Pro 7 `xmeml` **v4** (default; or v5 via `--version 5`) linking once via `<file id="file-1">` | Synchronized integer `<timebase>` + `<ntsc>` rate tags across sequence/file/clipitems (zero Premiere tick drift), `display_width × display_height`, preserved source timecode, reciprocal video-to-audio `<link>` blocks, and colored sequence `<marker>` elements |
| **`*_roughcut.mp4`** | **Any Media Player / Quick Review** | Standalone rendered H.264 (`libx264`, `yuv420p`, CRF 20, `-fps_mode cfr`) + AAC (`192k`) video using exact integer frame trims (`trim=start_frame=S:end_frame=E`) | Exact rough-cut timing with `12ms` `hsin` audio micro-fades (`afade`) applied after `asetpts=PTS-STARTPTS` so cut boundaries play smoothly with zero digital clicks or pops |

> **Free Trial Cap Note:** In Free Trial mode (or when `--max-duration` is passed to the exporters), Pared Studio cleanly truncates the exported timeline at exact integer frame boundaries (e.g., `180` seconds / 3 minutes) without corrupting XML structure or audio sync.

---

## 2. DaVinci Resolve (Free & Studio) — `.fcpxml` Import Guide

### Step-by-Step Import
1. **Keep your source video in place:** Ensure your original video file is still at the same path Pared Studio analyzed (do not move or rename it before importing).
2. **Open DaVinci Resolve** (Free or Studio) and open your Project.
3. Open the timeline import dialog via **`File → Import → Timeline...`** (shortcut: **`Ctrl+Shift+I`**).
4. Browse to and select your exported `*_roughcut.fcpxml` file, then click **Open**.
5. In the **Import XML / FCPXML** dialog, use these recommended settings:
   - **Timeline Name:** Keep Pared Studio's default timeline name or enter your own.
   - **Automatically set project settings:** **Checked** (recommended for new projects so Resolve adopts the exact rational frame rate and resolution from Pared Studio's `<format>` tag, including `1080x1920` / `2160x3840` for vertical footage).
   - **Automatically import source clips into media pool:** **Checked** so Resolve automatically reads `<media-rep kind="original-media" src="file:///C:/...">` and links your source clip cleanly.
   - **Ignore file extensions when matching:** Leave unchecked unless you intentionally relinked to a transcoded derivative with a different extension (e.g., `.mov` vs `.mp4`).
6. Click **OK**. Resolve creates the rough-cut timeline and opens it in the **Edit** page.

### DaVinci Resolve 3-Click Verification Checklist

Run through these three quick checks right after import:

- [ ] **Click 1 — Timeline & Format Check:** Open **Timeline Settings** (right-click the timeline in the Media Pool → *Timelines → Timeline Settings*, or press **`Shift+9`** for Project Settings). Confirm the timeline **Resolution** (e.g., `1920x1080`, `3840x2160`, or `1080x1920` vertical) and **Timeline Frame Rate** (`23.976`, `24`, `25`, `29.97` DF/NDF, `30`, `50`, `59.94`, `60`) match your source file, and confirm the timeline shows multiple clean-cut clips rather than one uncut clip.
- [ ] **Click 2 — Media Relink / Zero `"Media Offline"` Check:** Scrub across the timeline and check the **Media Pool** and **Viewer**. Confirm there are **zero red `"Media Offline"`** frames and only **one** master source clip in the Media Pool. *(If any clip appears offline, see [TROUBLESHOOTING_VFR_TIMECODE.md](TROUBLESHOOTING_VFR_TIMECODE.md#4-fixing-media-offline--windows-path-relinking).)*
- [ ] **Click 3 — Spacebar Playback Sync & Edit Index Marker Check:** Press **`Spacebar`** to play across 3–4 cut points and near the end of the timeline—verify crisp edits, clean audio transitions, and zero lip-sync drift. Then click **Edit Index** (top-left toolbar of the Edit page) to verify all **`[B-Roll]`** and **`[Review]`** markers appear with their titles and notes.

---

## 3. Adobe Premiere Pro — FCP7 `.xml` Import Guide

### Step-by-Step Import
1. **Keep your source video in place** at the path Pared Studio analyzed.
2. **Open Adobe Premiere Pro** and open your Project.
3. Go to **`File → Import...`** (shortcut: **`Ctrl+I`**), or drag and drop the `*_roughcut.xml` file directly into the **Project** panel.
4. Select your exported `*_roughcut.xml` file and click **Open**.
5. Premiere imports the rough-cut sequence and links the single source clip in your Project panel. Double-click the sequence to open it in the **Timeline** panel.

### Adobe Premiere Pro Verification Checklist

- [ ] **Single Media Bin Item (`<file id="file-1">`):** Look in the **Project** panel and verify your source video appears **once** (Pared Studio writes the full `<file id="file-1">` definition only on the first `<clipitem>` and references `<file id="file-1"/>` for all subsequent cuts so your bin never gets cluttered with duplicates).
- [ ] **Linked Mono / Stereo Audio Tracks:** Click any video clip on **`V1`** in the Timeline and confirm its corresponding audio clip(s) on **`A1`** (mono) or **`A1` + `A2`** (stereo) highlight together automatically. Pared Studio writes reciprocal `<link>` blocks and `<sourcetrack>` channel mappings for every kept segment.
- [ ] **Sequence Frame Rate & Timebase Check:** Open **`Sequence → Sequence Settings...`** and confirm:
  - **Timebase** matches your source rate (`23.976`, `24`, `25`, `29.97`, `30`, `50`, `59.94`, `60`). Pared Studio keeps `<timebase>` + `<ntsc>` identical across `<sequence>`, `<file>`, `<timecode>`, and every `<clipitem>` to eliminate Premiere tick drift.
  - **Frame Size** matches your source display dimensions (including `1080x1920` or `2160x3840` for vertical 9:16 video) with **Square Pixels (1.0)**.
  - **Display Format** matches Drop-Frame (`;`) or Non-Drop-Frame (`:`) timecode when applicable.
- [ ] **Sequence Markers Panel Check:** Open **`Window → Markers`** (`Shift+8`) and ensure the Timeline panel is focused. Verify that **`[B-Roll]`** (Blue) and **`[Review]`** (Yellow) sequence markers appear at their exact positions with full names and comments.

---

## 4. Marker Color Legend (`[B-Roll]` vs `[Review]`)

Pared Studio generates optional transcript-based timeline markers snapped strictly to kept video frames:

| Prefix | Type | Intended Color | Meaning |
| :--- | :--- | :--- | :--- |
| **`[B-Roll]`** | `b_roll` | **Blue** | Topic shifts, transitions, and visual cutaway opportunities (e.g., *"Cutaway / B-Roll cue"*). |
| **`[Review]`** | `review` | **Yellow** | Hesitations, spoken self-corrections, or borderline fuzzy-similarity repeats (`0.45–0.68`) flagged for a quick human double-check. |

### How DaVinci Resolve Handles FCPXML Markers (Important)
Pared Studio's `exporters/fcpxml_exporter.py` writes DTD-valid FCPXML v1.10 `<marker>` elements inside each `<asset-clip>`:
- **`[B-Roll]` markers** are written as standard `<marker start="..." duration="..." value="[B-Roll] ..." note="..."/>`.
- **`[Review]` markers** are written as incomplete To-Do markers: `<marker start="..." duration="..." value="[Review] ..." note="..." completed="0"/>`.

**Known Resolve Importer Behavior:** DaVinci Resolve's FCPXML importer historically maps imported FCPXML `<marker>` elements to default **Blue** (and ignores `completed="0"` on some Resolve Free/Studio builds), which means both `[B-Roll]` and `[Review]` markers may appear **Blue** on the Resolve timeline ruler.

**How to Inspect & Filter Markers in DaVinci Resolve:**
1. **On the Timeline:** Hover over any marker, double-click it, or use **`Shift+Down`** / **`Shift+Up`** (or *Mark → Go To → Next/Previous Marker*) to read the **`[B-Roll]`** or **`[Review]`** title prefix and detailed `note` / `Cue: "..."` text.
2. **In the Edit Index (Fastest Workflow):**
   - Click **Edit Index** in the upper-left toolbar of the Edit page.
   - Click the **`...` (Options)** menu in the Edit Index header and choose **Show Markers → All** (or **Clip Markers**).
   - Type **`[Review]`** or **`[B-Roll]`** into the Edit Index search box to list and jump directly to every review checkpoint or cutaway cue. *(Tip: You can right-click filtered `[Review]` markers in the timeline/list and change their color to Yellow inside Resolve if you prefer visual color separation while editing.)*

### How Adobe Premiere Pro Handles FCP7 `xmeml` Markers
Pared Studio's `exporters/premiere_xml_exporter.py` writes sequence-level `<marker>` elements directly inside `<sequence>` with:
- `<name>` prefixed with **`[B-Roll]`** or **`[Review]`**
- `<comment>` containing the marker note and `Cue: "..."`
- `<in>` set to the exact sequence frame (`<out>` set to `-1` for point markers, or `timeline_frame + duration_frames` for range markers)
- **Both** standard FCP7 `<color>` RGBA tags (`(66, 133, 244, 255)` for Blue; `(244, 180, 0, 255)` for Yellow) **and** Premiere's native 32-bit unsigned ABGR `<pproColor>` tag, so **Blue `[B-Roll]`** and **Yellow `[Review]`** markers display in distinct Blue and Yellow colors in Premiere Pro's Timeline ruler and **Markers** panel.

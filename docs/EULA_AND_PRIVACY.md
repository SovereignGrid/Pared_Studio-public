# Pared Studio v1.0.0 — End-User License Agreement & Privacy Notice

**Product:** Pared Studio v1.0.0  
**Publisher:** Sovereign Grid  
**Effective Date:** 2026  

By installing, launching, or using Pared Studio, you agree to the terms summarized below and to the full legal policies published by Sovereign Grid.

---

## 1. End-User License Agreement (EULA) Summary

### License Grant
Subject to your compliance with this Agreement and our [Licensing Policy](https://sovereigngrid.app/legal/licensing), Sovereign Grid grants you a non-exclusive, non-transferable, revocable license to install and run Pared Studio on Windows PCs that you own or control:

- **Free Trial (`$0`, no key required):** Full offline analysis, interactive script editing, waveform review, and `Skip Cuts` preview on any clip, with exports (`.fcpxml`, `.xml`, `.mp4`) capped at the first **3 minutes (180 seconds)** of the rough-cut timeline.
- **Pared Studio Pro — Monthly (`$14.99/mo` launch special):** Removes the 3-minute export cap for the duration of an active subscription. Includes a **14-day offline grace window** between silent online validations (with system-clock rollback protection) and activation on up to **3 devices**.
- **Pared Studio Pro — Lifetime (`$129` one-time, card or USDT TRC-20 crypto):** Removes the 3-minute export cap permanently for v1.x. Once activated on a PC, Lifetime licenses remain permanently usable offline without requiring periodic re-validation. Includes activation on up to **3 devices**.

### Device Management & Restrictions
- You may transfer an activation to a new PC at any time by clicking **Deactivate This PC** inside Pared Studio or via the [Polar Customer Portal](https://polar.sh/sovereign-grid/portal).
- You may not redistribute, resell, sublicense, reverse-engineer, or circumvent Pared Studio's license verification or trial export limits.
- You retain **100% ownership** of all video files, audio files, transcripts, `.cut_plan.json` sessions, and exported timelines (`.fcpxml`, `.xml`, `.mp4`) you create with Pared Studio.

### Warranty Disclaimer & Limitation of Liability
Pared Studio is provided **"AS IS"** without warranties of any kind, express or implied. Because Pared Studio performs non-destructive analysis and never modifies your original camera files, you remain responsible for maintaining backups of your source media and verifying exported timelines prior to final delivery. To the maximum extent permitted by law, Sovereign Grid shall not be liable for indirect, incidental, or consequential damages arising from use of the software.

### Third-Party Open-Source Components
Pared Studio uses open-source components including standalone `ffmpeg.exe`/`ffprobe.exe` (invoked strictly as separate executables via `subprocess`), PySide6 (LGPLv3), `faster-whisper` (MIT), CTranslate2 (MIT), Silero VAD (MIT), NumPy (BSD-3-Clause), RapidFuzz (MIT), and `huggingface_hub` (Apache-2.0). See [Third-Party Licenses](THIRD_PARTY_LICENSES.txt) for complete notices and source references.

---

## 2. Privacy Notice — 100% Offline, Zero-Telemetry Guarantee

Pared Studio is engineered from the ground up as a **local-first, privacy-respecting desktop application**:

- **Zero Media or Transcript Uploads:** Your video files, extracted WAV audio, Whisper transcripts, cut plans, and exported NLE timelines **never leave your Windows PC**. All speech transcription, silence detection, filler/bad-take analysis, preview playback, and exports run **100% locally** on your CPU or GPU.
- **Zero Telemetry or Analytics:** Pared Studio contains **no** analytics SDKs, crash-reporting beacons, usage trackers, or advertising identifiers.
- **No Hosted Sovereign Grid Backend:** Sovereign Grid does not operate a relay server that tracks your app launches or editing sessions.

### Exactly When Pared Studio Connects to the Internet
Pared Studio makes outbound HTTPS requests in only **two explicit cases**:

1. **Optional One-Time Whisper Model Download:** When you confirm a speech-model download, Pared Studio downloads the selected model files from Hugging Face directly into `%LOCALAPPDATA%\ParedStudio\models\`. Once downloaded, transcription runs completely offline.
2. **License Key Activation, Validation & Deactivation:** When you enter a Pro license key (or periodically during an active Monthly subscription), Pared Studio communicates directly with our Merchant of Record, **Polar.sh**, via its public Customer Portal License Key API (`https://api.polar.sh/v1/customer-portal/license-keys/`). Only the license key, public Organization ID, and a local machine/instance label are transmitted—**never** your media, filenames, or transcripts.

### Local Data Stored on Your PC
All application data is stored locally under `%LOCALAPPDATA%\ParedStudio\`:
- `models\` — Downloaded local Whisper speech models
- `session\` — Temporary 16 kHz preview WAVs and auto-saved `.cut_plan.json` sessions
- `license\` — Signed local license activation cache (`license.json`)
- `logs\` — Rotating local diagnostic logs (`pared_studio.log`), never uploaded automatically

You can delete any or all of these folders at any time.

---

## 3. Full Legal Policies & Contact

For the complete, binding legal documents and support channels, visit Sovereign Grid online:

- **Terms of Service:** [https://sovereigngrid.app/legal/terms](https://sovereigngrid.app/legal/terms)
- **Privacy Policy:** [https://sovereigngrid.app/legal/privacy](https://sovereigngrid.app/legal/privacy)
- **Licensing Policy:** [https://sovereigngrid.app/legal/licensing](https://sovereigngrid.app/legal/licensing)
- **Contact Form:** [https://sovereigngrid.app/contact](https://sovereigngrid.app/contact)
- **Support Email:** [info@sovereigngrid.app](mailto:info@sovereigngrid.app)

> Need help with activation, device limits, or troubleshooting? See the [FAQ & Troubleshooting Guide](FAQ_AND_TROUBLESHOOTING.md).

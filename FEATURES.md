# BTG Yuna Recode — Feature Overview

## Automated Media Recoding Engine
- **HEVC / H.265 Transcoding (`libx265`)**: Converts H.264, MPEG-4, AVI, MP4, MOV, WMV, TS, M2TS, and 20+ video formats into compact Matroska (`.mkv`) containers.
- **Lossless Video Stream Copy**: Preserves existing HEVC/H.265 video streams without re-encoding when only container remuxing or audio normalization is needed.
- **Smart Single-Track Audio Normalization**:
  - Automatically promotes non-commentary English audio when a multi-track file's default audio is non-English.
  - Copies compliant AAC stereo tracks losslessly (`-c:a:0 copy`) and transcodes surround/legacy audio (AC3, DTS, TrueHD, MP3, etc.) to 160 kbps AAC stereo.
- **Subtitle & Metadata Preservation**: Copies SRT, ASS/SSA, PGS, DVD, WebVTT, and DVB subtitles; converts `mov_text` to SRT; preserves chapters and metadata.
- **Odd-Dimension Padding**: Automatically pads odd width/height frames to even dimensions for `yuv420p` HEVC compatibility.
- **Zero-Dependency Bundled Tools**: Embeds compressed `ffmpeg.exe.gz` and `ffprobe.exe.gz` inside the executable and extracts them automatically on first run.

## Verification, Safety & Reliability
- **Full-Decode A/V Integrity Check**: Every recoded file must pass compliance probing, duration tolerance checks, and a full `ffmpeg -v error -xerror -f null -` decode test before replacing the source.
- **Smaller-File Guarantee**: Automatically discards recoded outputs that are larger than or equal to the source file (`skipped_larger`), keeping the smaller original intact.
- **Atomic File Swap & Rollback**: Replaces originals using a safe rename-backup-copy-commit workflow with automatic rollback and low-disk-space handling.
- **Active Playback / Locked File Resilience**: Copies readable in-use files to local cache for encoding, then stages verified outputs in a 2-hour retry queue (`pending_delete`) until the lock clears.
- **DriveGuard Protection**:
  - Blocks UNC paths, mapped network drives, and network-targeted junctions/symlinks.
  - Guards system drive `C:` with an explicit confirmation workflow.
  - Excludes OS, program, VCS, cache, and tool directories automatically.
- **Crash-Resilient SQLite Tracking**: Persists library inventory, codecs, sizes, statuses, and cumulative bytes saved in WAL-mode SQLite (`yuna-recode.db`), automatically recovering interrupted `recoding` jobs on restart.
- **Low-Priority Background Execution**: Runs FFmpeg/FFprobe at `Idle` CPU priority and low I/O priority (`NtSetInformationProcess`) with periodic working-set memory trimming.

## System Tray & Dark-Theme Dashboard UI
- **Silent Tray-First Startup**: Launches unobtrusively into the Windows notification area with live tooltip progress (clamped to 127 characters) and per-directory single-instance mutex locking.
- **Status & Queue Dashboard**: Sleek dark-theme WinForms dashboard (opened via tray double-click or menu) displaying live KPI cards (Tracked, In Queue, Completed/HEVC, Space Saved), active encode progress bar, recent recode jobs table, Pause/Resume/Rescan controls, license badge, and software update bar.
- **Real-Time FileSystemWatcher**: Automatically detects newly added or renamed videos with configurable write-stability settling, backed by periodic full-library scans.

## BTG Licensing & Security
- **Pure-Managed RFC 8032 Ed25519 Verification**: Zero third-party crypto dependencies with an embedded, out-of-order XOR-masked public key.
- **Hardware-Bound Offline Leases**: Binds `license.dat` to a deterministic SHA-256 Windows HWID (SMBIOS/Motherboard UUID + MachineGuid + CPU) with 30-day offline grace.
- **6-Hour Silent Background Refresh & Instant Revocation**: Automatically renews leases every 6 hours and immediately stops recoding, deletes `license.dat`, and locks the app on HTTP 403 revocation.
- **Built-In Activation & Management Dialogs**: Dark-theme `ActivationForm` for initial activation and `LicenseInfoForm` for viewing masked key, expiry countdown, HWID copy, and one-click machine deactivation.

## BTG Auto-Updates & Distribution
- **IIS `latest.yml` Auto-Updater**: Checks `https://beardedtechnicalgroup.ca/downloads/YunaRecode/latest.yml` 8 seconds after startup, every 4 hours, and manually on demand.
- **Cryptographic Hash Verification**: Strictly verifies SHA-512 (base64/hex) or SHA-256 (hex) of every downloaded installer before staging.
- **Seamless Silent Upgrades**: Supports one-click **Install & Restart** (`/SILENT`) via a hidden detached PowerShell helper and automatic silent install on quit (`/VERYSILENT`).
- **Single-File Inno Setup 6 Installer**: Packages the self-contained `win-x64` executable into `BTG-YunaRecode-Setup.exe` with `PrivilegesRequired=lowest`, Start Menu / Desktop shortcuts, and IIS `web.config` + `latest.yml` deployment scripts.

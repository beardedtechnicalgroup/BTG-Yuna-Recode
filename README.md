<p align="center">
  <img src="assets/btg_yunarecode_logo.png" alt="BTG Yuna Recode Logo" width="220" />
</p>

# BTG Yuna Recode

![.NET 11](https://img.shields.io/badge/.NET-11.0--windows-512BD4?style=flat-square&logo=dotnet)
![Platform](https://img.shields.io/badge/Platform-Windows%20x64-0078D6?style=flat-square&logo=windows)
![Codec](https://img.shields.io/badge/Target-H.265%20%2F%20HEVC%20%2B%20AAC%20Stereo%20MKV-38BDF8?style=flat-square)
![Version](https://img.shields.io/badge/Version-1.0.0-10B981?style=flat-square)

**BTG Yuna Recode** is a silent, Windows system-tray automated H.265/HEVC media recoder built by **Bearded Technical Group**. It continuously monitors a local media library, converts non-compliant videos into space-efficient **Matroska (`.mkv`) + HEVC (`libx265`) + AAC Stereo** files, cryptographically verifies every output stream before replacing the original, and tracks total disk space saved in an embedded SQLite database.

---

## Screenshot Gallery

| Status & Queue Dashboard | License Activation |
| :---: | :---: |
| ![Status & Queue Dashboard](screenshots/01-status-dashboard.png) | ![License Activation](screenshots/02-license-activation.png) |

| License Management | Auto-Update Ready |
| :---: | :---: |
| ![License Management](screenshots/03-license-management.png) | ![Auto-Update Ready](screenshots/04-updates-ready.png) |

---

## Encoding Pipeline & A/V Verification

BTG Yuna Recode bundles compressed `ffmpeg.exe.gz` and `ffprobe.exe.gz` directly inside the single-file executable and extracts them automatically on first launch.

1. **Smart Compliance Probe**: Already-compliant `.mkv` files with `hevc`/`h265` video and a single `aac` stereo track are marked `compliant` and never touched.
2. **Intelligent Audio Selection**: Reduces multi-track files to a single primary track—automatically promoting a non-commentary English track when the default stream is non-English, and copying AAC stereo losslessly or transcoding surround audio to 160 kbps AAC stereo.
3. **Subtitle & Metadata Preservation**: Copies standard subtitle formats (`srt`, `subrip`, `ass`, `ssa`, `hdmv_pgs_subtitle`, `dvd_subtitle`, `webvtt`, `dvb_subtitle`), converts `mov_text` to `srt`, and preserves chapters and container metadata.
4. **Odd-Dimension Auto-Padding**: Automatically applies `pad=ceil(iw/2)*2:ceil(ih/2)*2` when source video dimensions are odd so `libx265` never fails.
5. **Strict Full-Decode A/V Verification**: Before any original file is replaced, the output `.mkv` is re-probed for compliance, duration-checked within tolerance, and run through a full `ffmpeg -v error -xerror -f null -` decode verification pass.
6. **Size Guarantee & Atomic Replacement**: If the recoded file is not smaller than the original, the original is kept untouched (`skipped_larger`). Otherwise, the replacement is swapped atomically with automatic rollback on failure and low-disk-space protection.
7. **In-Use / Locked File Handling**: If a video is currently being played or streamed, BTG Yuna Recode copies it to local cache, encodes and verifies it, and retries the atomic swap for up to 2 hours (`pending_delete`) before safely abandoning the replacement without touching the original.
8. **Low-Impact Background Execution**: Runs FFmpeg/FFprobe at `Idle` CPU priority and low I/O priority (`NtSetInformationProcess`) so media servers and interactive desktop sessions stay responsive.

---

## DriveGuard Safety

- **Local Drives Only**: Rejects UNC paths (`\\server\share`), mapped network drives, and symlinks/junctions pointing to network locations.
- **System Drive Protection**: Prompts for explicit confirmation before operating on `C:` (or requires `--accept-c-drive` in headless mode).
- **Automatic Exclusions**: Never traverses `Windows`, `Program Files`, `Program Files (x86)`, `ProgramData`, `AppData`, `$Recycle.Bin`, `System Volume Information`, `.git`, `node_modules`, cache directories, or tools directories.
- **Transient File Filtering**: Ignores `.tmp`, `.part`, `.crdownload`, `.!qB`, and internal `.yuna_tmp.` / `.yuna_old` staging files.

---

## CLI Flags

| Flag | Description |
| :--- | :--- |
| `--target <path>` | Override the root media directory to watch and scan (defaults to executable directory). |
| `--cache <path>` | Override the local SSD cache directory for temp recoding and `yuna-recode.db`. |
| `--tools <path>` | Override the directory where `ffmpeg.exe` and `ffprobe.exe` are extracted/located. |
| `--preset <name>` | Override the `libx265` preset (default: `medium`). |
| `--crf <int>` | Override the `libx265` CRF quality factor (default: `23`). |
| `--threads <int>` | Override maximum encoder threads (default: half of logical cores, clamped 2–12). |
| `--stable-ms <int>` | File stability settle delay in milliseconds (default: `2500`). |
| `--accept-c-drive` | Acknowledge the `C:` system drive safety warning non-interactively. |
| `--non-interactive` | Suppress GUI prompts; exits with a non-zero code if unlicensed or misconfigured. |
| `--test-once` | Run a single scan + recode pass non-interactively and exit. |

---

## Installation

Download and run the single-file Windows installer:

- **`BTG-YunaRecode-Setup.exe`** (per-user Inno Setup 6 installer — no admin privileges required)
- Installs to `%LOCALAPPDATA%\Programs\BTG Yuna Recode\` with Start Menu and optional Desktop shortcuts.
- Launches silently to the Windows system tray; double-click the tray icon or right-click **Open Dashboard...** at any time to inspect live progress, queue history, savings, license status, and updates.

---

## BTG Licensing & Auto-Updates

### Ed25519 Offline-Capable Licensing
- Product ID: `btg-yunarecode`
- Cryptographic verification uses a pure-managed RFC 8032 Ed25519 verifier with an embedded public key—no external dependencies.
- Licenses are bound to a deterministic SHA-256 Machine Hardware ID (Motherboard/SMBIOS UUID + Windows MachineGuid + CPU) and stored at `%APPDATA%\BeardedTechnicalGroup\btg-yunarecode\license.dat`.
- Supports 30-day offline leases with silent 6-hour background refreshes against `https://license.beardedtechnicalgroup.ca/api/activate`, instant revocation locking on HTTP 403, and self-service machine slot release via **License & Activation... → Deactivate This PC**.

### Automatic Updates
- Checks `https://beardedtechnicalgroup.ca/downloads/YunaRecode/latest.yml` 8 seconds after startup, every 4 hours, and on demand via **Check for Updates...**.
- Downloads newer installers to `%LOCALAPPDATA%\BTG Yuna Recode\updates` and strictly verifies SHA-512 (or SHA-256) before staging.
- Supports one-click **Install & Restart** (`/SILENT`) from the dashboard or tray balloon, plus automatic silent install on exit (`/VERYSILENT`).

---

## Building from Source

### Prerequisites
- [.NET 11 SDK](https://dotnet.microsoft.com/) (Windows x64)
- [Inno Setup 6](https://jrsoftware.org/isinfo.php) (`ISCC.exe`) for building the single-file installer

### Run Tests
```powershell
dotnet test .\src\BtgYunaRecode.slnx
```

### Build Single-File Installer + Update Feed
```powershell
.\build-installer.ps1
```
Produces `dist\BTG-YunaRecode-Setup.exe`, `dist\latest.yml`, and `dist\web.config`.

---

*Built with precision by **Bearded Technical Group** — [beardedtechnicalgroup.ca](https://beardedtechnicalgroup.ca)*

# CleanSweep — System Cleaner (Beta)

Safe, fast Windows system cleaner, preloaded disk space analyzer, and full-PC app uninstaller by **MapMyBizz**.

> **Beta notice:** CleanSweep `v1.2.2` is currently in Beta. Always review preview lists before confirming deletions — especially Windows Registry entries and manual-review folders.

## Download
Download the latest installer from the **[Releases](https://github.com/SELIXX07/cleansweep-releases/releases/latest)** page:
- **`CleanSweep_Setup_v1.2.2_Beta.exe`** — Windows 10/11 (64-bit) installer with uninstaller

*(Because this standalone installer is not yet code-signed with an EV certificate, Windows SmartScreen may show an "Unknown publisher" prompt. You can verify the file using the SHA-256 checksum listed in the release notes. A Microsoft Store edition is also pending certification.)*

## Key Features
- **Preview-Before-Delete Safety** — Recycle Bin recovery is enabled by default, core OS/browser files are protected automatically, and an optional Windows System Restore Point checkbox is provided before deletion.
- **Junk & Browser Cleaner** — Windows temp files, Recycle Bin, crash dumps, and safe browser caches.
- **Preloaded Disk Space Analyzer** — Single-pass folder tree indexing for instant back/forward navigation and direct file/folder deletion.
- **Full-PC App Uninstaller & Leftover Scanner** — Runs native uninstallers with proper elevation and scans drives, AppData, Program Files, shortcuts, scheduled tasks, and Windows Registry entries (registry/manual items unchecked by default).
- **Large & Duplicate File Finder** — Exact SHA-256 duplicate matching and oversized file discovery.
- **Dev & Hygiene Tools** — pip, npm, and Gradle cache cleanup plus empty folder detection.
- **Startup Manager & Audit Logs** — Backup/restore startup entries and inspect `.log` / `.jsonl` deletion records locally under `%APPDATA%\CleanSweep\logs\`.
- **Light & Dark Themes** — Defaults to Light Mode (`Porcelain Studio`) with instant Dark Mode (`Deep Obsidian`), custom accent colors, and optional Liquid Glass cards.

## Privacy
CleanSweep runs locally on your PC with **no ads, no analytics, no telemetry, and no account required**. Settings, backups, and audit logs remain inside `%APPDATA%\CleanSweep\`.

## Issues & Feedback
Found a bug or have a feature request? Open an issue in this repository.

---
© 2026 **MapMyBizz**. All rights reserved.

# Game Trace

**Game Trace** is a native Windows desktop application for **historical game discovery**, **save-state & forensic artifact inspection**, and **playtime chronometry reconstruction**. It finds both currently installed games and *previously installed / uninstalled* games whose traces still remain on your PC — without executing any game binaries or modifying your files.

![Game Trace Dashboard](docs/screenshots/dashboard.jpg)

---

## What It Does
- **Discovers Installed & Ghost (Uninstalled) Games:** Recovers titles from leftover folders, Windows Documents/Saved Games/AppData directories, launcher configs, and registry traces.
- **Reconstructs Playtime & Activity History:** Pairs startup/shutdown timestamps from engine logs (Unreal, Unity, generic logs) and correlates Steam telemetry & Windows execution artifacts into a 6-month **Activity Chrono** heatmap.
- **Inspects Save Files & Achievements:** Locates residual save files, emulator achievement databases (Goldberg/INI), and supporting forensic evidence with direct file-location lookup.
- **High-Res Poster Library:** Fetches box art via Steam Official CDN, SteamGridDB, and IGDB (with an offline procedural fallback) inside a frosted-glass poster grid.

### Screenshots

| Scan & Discover | Ghost Library |
| :---: | :---: |
| ![Scan & Discover](docs/screenshots/scan-discover.jpg) | ![Ghost Library](docs/screenshots/ghost-library.jpg) |

| Activity Chrono & Session Heatmap |
| :---: |
| ![Activity Chrono](docs/screenshots/activity-chrono.jpg) |

---

## How It Works
Game Trace performs **strictly read-only** discovery across your machine:
1. **Known Folders & Adaptive Documents Traversal:** Resolves standard, redirected, and OneDrive-backed `Documents`, `Saved Games`, `LocalAppData`, and `AppData` directories, inspecting nested publisher/developer folders and proprietary save formats.
2. **Launcher Metadata:** Reads local Steam (`localconfig.vdf`, `appinfo.vdf`, manifests), Epic, GOG, Ubisoft, EA, Xbox, and Battle.net metadata where present.
3. **Engine Logs & Windows Forensics:** Extracts timestamps from Unreal/Unity/engine logs and Windows `UserAssist`, `Prefetch`, `BAM/DAM`, `Uninstall` registry keys, and `EventLog`.
4. **Local SQLite Archive:** Stores all discovered games, evidence items, and reconstructed sessions locally in `%LOCALAPPDATA%\GameTrace\Data\gametrace.db` (no cloud telemetry is ever sent).

---

## System Requirements
- **OS:** Windows 10 or Windows 11 (64-bit / `x64`)
- **Runtime:** **None required** — the standalone `GameTrace.App.exe` bundles the `.NET 9` Desktop Runtime and native libraries (`SQLite`, `SkiaSharp`).
- **Permissions:** Standard user permissions work for most scans. Running as **Administrator** is optional and only needed to read protected Windows `Prefetch` (`C:\Windows\Prefetch`) and `BAM/DAM` registry traces.
- **Network:** Optional — 100% functional offline; internet access is only used to download cover artwork.

---

## How to Install & Run
1. Go to the **[Releases](https://github.com/SURYAKNIGHT17/GameTrace-Releases/releases)** page.
2. Download **`GameTrace.App.exe`** from the latest release (`v1.0.0`).
3. Move `GameTrace.App.exe` to any folder you like (e.g., `Desktop\GameTrace\` or `Documents\GameTrace\`).
4. Double-click **`GameTrace.App.exe`** to launch, then click **INITIATE RADAR SCAN** → **Start Discovery Scan**.

---

## Troubleshooting (If It Is Not Working)
- **Windows SmartScreen ("Windows protected your PC"):** Click **More info** → **Run anyway** (the standalone `.exe` is unsigned).
- **Antivirus False Positive:** Single-file self-extracting `.NET` executables can occasionally trigger heuristic warnings. Add an exclusion for `GameTrace.App.exe` or verify the file comes directly from the official GitHub Release.
- **App Fails to Start / Closes Immediately:** Check the logs at `%LOCALAPPDATA%\GameTrace\Logs\` (`crash.log`, `startup_trace.log`, `gametrace.log`). Ensure you are on 64-bit Windows 10/11.
- **Missing Windows Prefetch / BAM Traces:** Right-click `GameTrace.App.exe` → **Run as administrator** before scanning.
- **Missing Cover Art:** Open **Ghost Library** → click **Fetch Missing Artwork** (requires internet) or configure a free SteamGridDB API key under **API Settings**.
- **Scan Seems Empty or Slow on Custom Drives:** Make sure you didn't point Custom Scan Folders at `C:\Windows` or an entire root drive with millions of system files; target specific game/backup folders instead.

---

## How to Uninstall
Game Trace makes **zero** Windows registry modifications and installs no background services:
1. Close **Game Trace** and delete **`GameTrace.App.exe`**.
2. *(Optional)* To remove its local database, artwork cache, and logs, press `Win + R`, enter `%LOCALAPPDATA%\GameTrace`, and delete that folder.

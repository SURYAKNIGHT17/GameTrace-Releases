# Game Trace

**Game Trace** is a native Windows desktop application for **historical game discovery**, **save-state & forensic artifact inspection**, and **playtime chronometry reconstruction**. It finds both currently installed games and *previously installed / uninstalled* games whose traces still remain on your PC — without executing any game binaries or modifying your files.

> **[⬇ Download Latest GameTrace.App.exe (Windows x64 Standalone)](https://github.com/SURYAKNIGHT17/GameTrace-Releases/releases/latest/download/GameTrace.App.exe)** · [All Releases](https://github.com/SURYAKNIGHT17/GameTrace-Releases/releases)

![Game Trace Dashboard](docs/screenshots/dashboard.jpg)

---

## What It Does
- **Discovers Installed & Ghost (Uninstalled) Games:** Recovers titles from leftover folders, Windows Documents/Saved Games/AppData directories, launcher configs, and registry traces — with persistent **Excluded Folder Paths** to skip unwanted directories.
- **Reconstructs Playtime & Activity History:** Pairs startup/shutdown timestamps from engine logs (Unreal, Unity, generic logs) and correlates Steam telemetry & Windows execution artifacts into a 6-month **Activity History** heatmap.
- **Inspects Save Files & Achievements:** Locates residual save files, emulator achievement databases (Goldberg/INI), and supporting forensic evidence with direct file-location lookup.
- **High-Res Poster Library:** Fetches box art via SteamGridDB, IGDB, Steam Official CDN, and the **VNDB Kana API** (for visual novels, no login/API key required), with an offline procedural fallback inside a responsive frosted-glass poster grid.
- **Adaptive Interface & Controls:** Features a collapsible sidebar, dynamic grid scaling when maximized, per-game Hide/Show toggles, a live title-bar status & responsiveness indicator, and an **Adaptive Color Matrix** that automatically extracts accent colors from custom wallpapers.

### What's New in v1.2.0
- **Smooth Async Poster Grid Scrolling:** Background-decoded thumbnails (`AsyncImageLoader`), frame-interpolated mouse-wheel scrolling, and isolated per-game artwork caching so cards never lag or show mismatched covers.
- **Persistent Scanner & Appearance Settings:** Scanner scopes, launcher/emulator toggles, and custom scan folders now persist in `Data/scan_settings.json` and wire directly into discovery; optics and audio settings persist in `Data/ui_settings.json`.
- **Automatic Windows Locale for Steam Store:** Automatically detects your Windows language/region for Steam Store lookups (with optional overrides in `Data/artwork_settings.json`) and expands official Steam CDN cover URLs.
- **Zero-Hardcoding Detection & Versioned SQLite Migrations:** Removed hardcoded per-game SQL/title tables in favor of generic detection, versioned `PRAGMA user_version` migrations, enforced SQLite foreign-key cascades, and tightened sequel/subtitle matching.

### What's New in v1.1.0
- **Title-Verified Artwork & Identity Matching:** Validates Steam AppIDs against real game titles before fetching covers, fixes collided AppID mappings, filters Steam64/binary ID junk folders, and prevents distinct games from collapsing during deduplication.
- **VNDB Integration:** Added public VNDB Kana API support (`api.vndb.org/kana/vn`) as a built-in artwork and metadata provider.
- **Excluded Folder Paths:** Exclude specific folders and their subfolders from scans in **Scan & Discover** (saved across restarts).
- **Title Bar Status & Responsiveness Indicator:** Shows live active section status and detects UI stalls in the window header.
- **Adaptive Color Matrix:** Automatically samples a matching 4-color accent palette whenever you choose a custom background wallpaper.
- **Layout & Library Polish:** Collapsible sidebar toggle, maximized multi-column grid expansion, Hide/Show game toggles, and clean UI copy.

### Screenshots

| Scan & Discover | Ghost Library |
| :---: | :---: |
| ![Scan & Discover](docs/screenshots/scan-discover.jpg) | ![Ghost Library](docs/screenshots/ghost-library.jpg) |

| Activity History & Session Heatmap |
| :---: |
| ![Activity Chrono](docs/screenshots/activity-chrono.jpg) |

---

## How It Works
Game Trace performs **strictly read-only** discovery across your machine:
1. **Known Folders & Adaptive Documents Traversal:** Resolves standard, redirected, and OneDrive-backed `Documents`, `Saved Games`, `LocalAppData`, and `AppData` directories, inspecting nested publisher/developer folders and proprietary save formats while honoring **Excluded Folder Paths**.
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
1. **[Click here to download `GameTrace.App.exe`](https://github.com/SURYAKNIGHT17/GameTrace-Releases/releases/latest/download/GameTrace.App.exe)** directly (or browse all versions on the **[Releases](https://github.com/SURYAKNIGHT17/GameTrace-Releases/releases)** page).
2. Move `GameTrace.App.exe` to any folder you like (e.g., `Desktop\GameTrace\` or `Documents\GameTrace\`).
3. Double-click **`GameTrace.App.exe`** to launch, then click **START DISCOVERY SCAN** → **Start Discovery Scan**.

---

## Troubleshooting (If It Is Not Working)
- **Windows SmartScreen ("Windows protected your PC"):** Click **More info** → **Run anyway** (the standalone `.exe` is unsigned).
- **Antivirus False Positive:** Single-file self-extracting `.NET` executables can occasionally trigger heuristic warnings. Add an exclusion for `GameTrace.App.exe` or verify the file comes directly from the official GitHub Release.
- **App Fails to Start / Closes Immediately:** Check the logs at `%LOCALAPPDATA%\GameTrace\Logs\` (`crash.log`, `startup_trace.log`, `gametrace.log`). Ensure you are on 64-bit Windows 10/11.
- **Missing Windows Prefetch / BAM Traces:** Right-click `GameTrace.App.exe` → **Run as administrator** before scanning.
- **Missing Cover Art:** Open **Ghost Library** → click **Fetch Missing Artwork** (requires internet) or configure a free SteamGridDB API key under **API Settings**.
- **Scan Seems Empty or Slow on Custom Drives:** Make sure you didn't point Custom Scan Folders at `C:\Windows` or an entire root drive with millions of system files; target specific game/backup folders or add noisy paths to **Excluded Folder Paths**.

---

## How to Uninstall
Game Trace makes **zero** Windows registry modifications and installs no background services:
1. Close **Game Trace** and delete **`GameTrace.App.exe`**.
2. *(Optional)* To remove its local database, artwork cache, and logs, press `Win + R`, enter `%LOCALAPPDATA%\GameTrace`, and delete that folder.

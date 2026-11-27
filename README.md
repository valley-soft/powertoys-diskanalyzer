# DiskAnalyzer — Standalone App, PowerToys Run Plugin & Command Palette Extension

[![Version](https://img.shields.io/badge/version-1.5.1-blue.svg)](https://github.com/valley-soft/powertoys-diskanalyzer/releases/latest)
[![Microsoft Store](https://img.shields.io/badge/Microsoft_Store-Available-0078D7?logo=windows&logoColor=white)](https://apps.microsoft.com/detail/9nf073kltvwn?hl=en-US&gl=US)
[![Platform](https://img.shields.io/badge/platform-Windows-lightgrey.svg)](https://github.com/valley-soft/powertoys-diskanalyzer)
[![PowerToys](https://img.shields.io/badge/PowerToys-v0.97.0+-orange.svg)](https://github.com/microsoft/PowerToys)
[![.NET](https://img.shields.io/badge/.NET-10.0-purple.svg)](https://dotnet.microsoft.com/download/dotnet/10.0)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](https://opensource.org/licenses/MIT)
10.0)
[![Download](https://img.shields.io/github/downloads/valley-soft/powertoys-diskanalyzer/total?style=flat&label=downloads&cacheSeconds=300\](https://github.com/valley-soft/powertoys-diskanalyzer/releases)


A [PowerToys Run](https://aka.ms/PowerToysOverview) plugin **and** a native Windows Command Palette extension that brings **TreeSize-like disk usage analysis** directly into your launcher — plus a full standalone GUI window. Instantly explore drive and folder sizes without leaving your keyboard.

**[🌐 Visit the Official DiskAnalyzer Website](https://valley-soft.github.io/powertoys-diskanalyzer/)**

<div align="center">
  <img src="docs/Images/standalone-app-ui ver 1.5.0.png" alt="DiskAnalyzer Hero Screenshot" width="800"/>
</div>

### 🚀 Install Instantly (Windows 11)
```powershell
winget install ValleySoft.DiskAnalyzer
```
*Or [download the MSIX directly from the Microsoft Store](https://apps.microsoft.com/detail/9nf073kltvwn).*

---

## Components

This project ships three tools, bundled into two easy installations:

| Component | Installation Method | How to trigger |
|-----------|-----------------|----------------|
| **Standalone App (WinUI 3)** & **Command Palette Extension** | Install the `.msix` package | Launch from Start Menu or open Windows Command Palette |
| **PowerToys Run Plugin** | Install the `.exe` installer | Open PowerToys Run (`Alt+Space`) and type `ds` keyword |

---

## Features

### Standalone App (WinUI 3)
- 🍩 **Interactive Donut Chart & Visual Bar Charts**: Dynamically visualize folder distribution, scale smoothly across window resizes, and tap slices to drill in
- 📁 **Top 100 Largest Files Tab**: Multithreaded whole-drive scan isolating the 100 largest files (including `pagefile.sys`, `hiberfil.sys`, and system files)
- 🕐 **Old & Large Files Filter**: One-click toolbar toggle isolating files >100 MB not modified in 12+ months with live badge count
- 🗑️ **Send to Recycle Bin**: Context menu action to safely send files or directories to the Windows Recycle Bin with a confirmation dialog
- 💾 **Export CSV**: Export complete disk analysis results to formatted `.csv` files (with Admin elevation save dialog fallback)
- 📁 **Windows File Explorer Context Menu**: Right-click any folder or drive in Windows Explorer and click **"Analyze with DiskAnalyzer"** to scan directly
- 🖼️ **Crisp Executable Icons**: True high-fidelity icon extraction (`ExtractIconEx`) for `.exe` and `.dll` binaries
- ⭐ **Microsoft Store Rating Prompt**: Professional, non-intrusive rating dialog after 3 completed scans
- 📊 **Live Item Count Status Bar**: Real-time status bar displaying exact item counts (e.g. `212 items`)
- 🗂️ **Deep Byte-for-Byte Scanning**: Scan any drive or folder with CPU-aware parallel threading
- ⬅️ **Breadcrumbs & Navigation**: Interactive address bar and back/forward history navigation
- 🔒 **Safe & Read-Only**: High-speed disk analysis with zero data deletion risk

### Command Palette Extension (Native Windows CmdPal)
- ⚙️ **Native Extension Settings**: Native `CommandProvider.Settings` integration for "Show Hidden Files" and "Max Scan Depth" controls
- 🚀 **3 Top-Level Shortcuts**: Direct entries for **Command Palette View**, **Standalone App**, and **PowerToys Run**
- 🔄 **Async Background Queries**: Non-blocking background disk scans with live progress rendering (`MOAPPLICATION_HANG` resilient)
- 📂 **In-Palette Drill-Down**: Explore subfolders directly inside Command Palette with an **"Up one level"** return item

### PowerToys Run Plugin (`ds` keyword)
- 🕒 **Recent Scans History (`ds recent`)**: Quick access to recent scan targets stored persistently in user profile
- 📊 **Richer Result Subtitles**: Formats both total size and item count (e.g. `42.3 GB · 15,823 items`)
- ⌨️ **Full Keyboard Navigation**: `Enter` to drill down, `Backspace` to go up one level, and `F5` to refresh/rescan in GUI
- 📊 **Collapsible Donut Side Panel**: Toggleable side panel in floating GUI window featuring a visual donut chart
- 🎨 **Live System Theme Sync**: Dynamically responds to system dark/light theme switches without restarting
- ▓ **High-Contrast Usage Bars**: Unicode contrast blocks (`█` / `░`) ensuring high legibility across dark and light themes
- 🖥️ List all drives with used / free / total space and a visual usage bar
- 📂 Browse any folder — subfolders and files ranked by size
- 🔍 Recursively find the largest files inside any path
- 📊 Show top-level subdirectories ranked by total size
- 🔎 Filter files by extension (e.g. find all `.mp4` files)
- 📁 Find empty folders inside any path
- 🪟 Launch the full standalone **GUI window** with `ds gui`
- ⚡ High-speed caching for instant query responses

---

## Screenshots

### Standalone App (WinUI 3)

Launch **DiskAnalyzer** from your Windows Start Menu to access the full standalone experience.

![GUI — Main Overview](docs/Images/standalone-app-ui%20ver%201.5.0.png)

![GUI — Donut Chart Analysis](docs/Images/standalone-app-donut-chart%20ver%201.5.0.png)

![GUI — Top 100 Files](docs/Images/standalone-app-top-files%20ver%201.5.0.png)

![GUI — Visual Bar Chart](docs/Images/standalone-app-visual-chart%20ver%201.5.0.png)

![GUI — Run as Administrator](docs/Images/standalone-app-run-as-admin.png)
*Note: Enabling the "Always Run as Administrator" toggle is only required the first time. The app will automatically save your preference for all future launches!*

![GUI — Administrator Banner](docs/Images/standalone-app-runas-admin-banner.png)

![GUI — Professional Help & Features Navigation](docs/Images/standalone-app-help-page%20ver%201.5.0.png)

![GUI — About Page](docs/Images/standalone-app-about-page%20ver%201.5.0.png)

### PowerToys Run Plugin & GUI

![Help commands overview](docs/Images/ptrun-help-commands.png)

![Help commands detailed](docs/Images/ptrun-help-commands-1.png)

![Recent scans history](docs/Images/ptrun-recent-scans.png)

![Scanning top-level folders on C:](docs/Images/ptrun-top-folders.png)

![PowerToys Run GUI Chart Panel](docs/Images/ptrun-gui-chart-panel.png)

### Command Palette Extension

![CmdPal - Screenshot 1](docs/Images/cmdpal-screenshot-1.png)
![CmdPal - Screenshot 2](docs/Images/cmdpal-screenshot-2.png)
![CmdPal - Screenshot 3](docs/Images/cmdpal-screenshot-3.png)

---

## Requirements

- [Microsoft PowerToys](https://github.com/microsoft/PowerToys) v0.97.0 or later
- Windows 10 / 11 (x64 or ARM64)
- .NET 10 Runtime (included with PowerToys)

---

## Installation

### Standalone App (WinUI 3) & Command Palette Extension (Unified MSIX)

1. Download **`ValleySoft.DiskAnalyzer.App_1.5.1_x64.msix`** (or `arm64`) from [Releases](https://github.com/valley-soft/powertoys-diskanalyzer/releases/latest)
2. **Double-click** the `.msix` file — Windows will launch the installer
3. Click **Install** (or **Update**)
4. You're done! The Standalone App will be in your Start Menu, and the Command Palette Extension will automatically be registered in the Windows Command Palette.

> 💡 **Troubleshooting Certificate Verification (Error 0x800B010A):**
> Because this MSIX is a sideloading release signed with a self-signed certificate, Windows requires you to install the certificate once before installing the app:
> 1. Download **`ValleySoft.cer`** from the [Releases](https://github.com/valley-soft/powertoys-diskanalyzer/releases/latest) assets.
> 2. Right-click the `.cer` file and select **Install Certificate**.
> 3. Select **Local Machine**, click Next.
> 4. Choose **Place all certificates in the following store**, click Browse, select **Trusted People**, click OK.
> 5. Click Next, then Finish. Now double-click the `.msix` file to install the app cleanly!

> **Recommended:** The Microsoft Store is the easiest way to install and keep the app automatically updated!
>
> [![Get it from Microsoft](https://get.microsoft.com/images/en-us%20dark.svg)](https://apps.microsoft.com/detail/9nf073kltvwn?hl=en-US&gl=US)
>
> Alternatively, you can install it instantly via the command line using `winget`:
> ```powershell
> winget install --id 9NF073KLTVWN --source msstore
> ```

---

### PowerToys Run Plugin

#### Method 1 — Standalone Installer (Recommended)

1. Download **`ValleySoft.DiskAnalyzerInstaller-v1.5.1-x64.exe`** (or `arm64`) from [Releases](https://github.com/valley-soft/powertoys-diskanalyzer/releases/latest)
2. **Exit PowerToys completely** — Right-click the PowerToys icon in the system tray → **Exit**
3. **Run the installer** — it will automatically extract and copy plugin files to:
   ```
   %LOCALAPPDATA%\Microsoft\PowerToys\PowerToys Run\Plugins\DiskAnalyzer\
   ```
4. **Restart PowerToys** from the Start menu
5. **Enable the plugin** — Open PowerToys Settings → PowerToys Run → Plugins → find **DiskAnalyzer** → toggle **ON**

#### Method 2 — Manual (ZIP)

1. Download the ZIP from [Releases](https://github.com/valley-soft/powertoys-diskanalyzer/releases/latest)
2. Exit PowerToys completely
3. Extract the ZIP to:
   ```
   %LOCALAPPDATA%\Microsoft\PowerToys\PowerToys Run\Plugins\DiskAnalyzer\
   ```
4. Restart PowerToys and enable the plugin in Settings

> **Note:** The unified MSIX package (Standalone App + Command Palette) is self-signed for open-source sideloading. To install it, you must either:
> 1. Enable **Developer Mode** in Windows Settings → System → For developers.
> 2. Or manually trust the certificate by downloading `ValleySoft.cer` from the Releases page, double-clicking it, clicking **Install Certificate**, selecting **Local Machine**, and placing it in the **Trusted Root Certification Authorities** store.

---

### Method 3 — Build from Source

Requires [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0).

```powershell
git clone https://github.com/valley-soft/powertoys-diskanalyzer.git
cd powertoys-diskanalyzer
.\build-v1.5.1.ps1
# Installers and MSIX packages appear in out\
```

---

## Usage

### PowerToys Run Plugin

Open PowerToys Run (`Alt+Space`) and type `ds` followed by a command.

| Command | Description |
|---------|-------------|
| `ds` | Show help and all available commands |
| `ds drives` | List all drives with used / free / total space and a usage bar |
| `ds recent` | Show last 5 scanned paths for instant re-scan |
| `ds C:\` | Scan a folder — shows subfolders and files sorted by size |
| `ds C:\Users\Photos` | Drill into any subfolder |
| `ds largest C:\` | Find the largest files recursively inside a path |
| `ds top C:\` | Show top-level subfolders ranked by total size |
| `ds ext C:\ .mp4` | Find the largest files of a specific extension |
| `ds empty C:\` | Find empty folders inside a path |
| `ds gui` | Open the WinUI 3 Standalone GUI window |
| `ds gui C:\Users` | Open the WinUI 3 Standalone GUI window pre-navigated to a specific folder |

#### Context Menu (right-click / `>` on any result)

| Shortcut | Action |
|----------|--------|
| `Ctrl+O` | Open in File Explorer |
| `Ctrl+C` | Copy path to clipboard |
| `Ctrl+Shift+C` | Copy size to clipboard |
| `Ctrl+Enter` | Drill down into the selected folder |
| `Ctrl+L` | Find largest files inside the selected folder |

#### Tips

- Clicking a folder result automatically prefills `ds <path>` so you can keep drilling down
- Paths with spaces are supported — wrap them in quotes: `ds "C:\My Folder"`
- Results are cached for 10 seconds to avoid redundant re-scans
- The `ds gui` window works independently — you can close PowerToys Run after launching it

---

### Command Palette Extension

Open the Windows Command Palette and click **ValleySoft Disk Analyzer** (or search for it). Then type directly:

| Command | Description |
|---------|-------------|
| `drives` | List all drives with used / free / total space |
| `top C:\` | Top-level folders ranked by size |
| `largest C:\` | Find the largest files recursively |
| `ext C:\ .mp4` | Find largest files of a specific extension |
| `empty C:\` | Find empty folders |
| `C:\Users` | Scan any absolute folder path — ranked by size |

Results appear **as you type** — scanning runs in the background with a *Scanning…* placeholder and updates automatically when done. Click any result to drill down interactively.

---

## Standalone App — How to Use

Launch **DiskAnalyzer** from your Windows Start Menu.

| Action | How |
|--------|-----|
| Scan a drive | Click the drive letter from the dropdown or sidebar |
| Pick a custom folder | Click **Browse...** to pick any folder on your PC |
| View bar charts | Switch to the **Visual Chart** tab in the main pivot |
| View donut charts | Switch to the **Donut Chart** tab to inspect folder space distribution (click slice to drill in) |
| Find top 100 largest files | Switch to the **Top Files** tab and click **Scan for Top Files** |
| Filter old & large files | Toggle the **🕐 Old & Large** toolbar button (>100 MB, modified 12+ months ago) |
| Drill into a subfolder | **Double-click** any folder row in the data grid or tap chart slices |
| Reveal a file | **Double-click** any file row — opens File Explorer |
| Send to Recycle Bin | **Right-click** any row in the grid and select **Send to Recycle Bin** |
| Export to CSV | Click **Export CSV** (includes numeric bytes for 100% accurate Excel sorting) |
| Go back | Click the **← Back** button or use the breadcrumb trail |
| Rescan current view | Click the **Refresh** button |
| Sort columns | Click any column header (Size/Allocated sort correctly by bytes) |

---

## Settings

### PowerToys Run Plugin Settings
Configure in PowerToys Settings → PowerToys Run → Plugins → DiskAnalyzer.

| Setting | Default | Description |
|---------|---------|-------------|
| Maximum results | 15 | Number of items to display (5–50) |
| Default scan depth | 1 | How many levels deep to scan (1–5) |
| Include hidden files | Off | Include items with the Hidden attribute |
| Show percentage of parent | On | Display what % of the parent each item uses |

### Command Palette Extension Settings
Configure directly inside Windows Command Palette settings.

| Setting | Default | Description |
|---------|---------|-------------|
| Show Hidden Files | On | Include files and folders with the Hidden attribute |
| Max Scan Depth | 0 (Unlimited) | Limit scan recursion depth (0 = unlimited, 1–10) |

---

## Project Structure

| File / Folder | Purpose |
|---------------|---------| 
| `Main.cs` | Plugin entry point — handles queries, results, and context menus |
| `Core/` | Shared class library containing the disk scanning engine |
| `Standalone App/` | WinUI 3 standalone application |
| `DiskAnalyzerWindow.xaml` / `.cs` | Legacy standalone GUI window (WPF) triggered via `ds gui` |
| `plugin.json` | PowerToys metadata (name, keyword, version, icons) |
| `docs/Images/` | README screenshots |
| `Images/` | Plugin icon assets (`DiskAnalyzerLight.png` / `DiskAnalyzerDark.png`) |
| `CmdPalExtension/` | Native Command Palette MSIX extension project |
| `Installer/` | Single-file native installer source |
| `build-v1.5.1.ps1` | Build script — compiles PT Run plugin + CmdPal MSIX + Standalone MSIX for x64 & ARM64 |
| `out/` | Final output directory for all generated artifacts |

---

## Roadmap

Looking to see what's coming next? Check out our official **[Project Roadmap](ROADMAP.md)** for our bi-weekly release schedule and upcoming features!

---

## Changelog

### v1.5.1 — 2026-09-09

#### Fixed & Improved
- 🛡️ **Self-Contained Windows App SDK Runtime**: Embedded the entire Windows App SDK runtime directly into the application package (`WindowsAppSDKSelfContained=true`), eliminating startup crashes (`0xc000027b`) on clean Windows installations without requiring external Store framework provisioning.
- 🎨 **Hardened Backdrop Initialization**: Removed declarative `MicaBackdrop` from XAML markup in favor of dynamic runtime initialization with graceful fallback for Windows 10, battery saver, and environments lacking hardware composition.
- 📊 **Top Files DataGrid Stability**: Fixed division-by-zero layout cycles on unmeasured inactive tabs by giving the Name column fixed sizing and lazily binding the items collection on tab activation.
- 🔄 **Synchronized App Metadata**: Updated internal version indicators, Help page "What's New (v1.5.1)" highlights, and fallback version strings across the suite.

### v1.5.0 — 2026-09-07

#### Added
- 🍩 **Interactive Donut Chart**: Added a dedicated Donut Chart tab in the Standalone App to visualize folder space distribution with responsive scaling, Fluent accent colors, center total size display, and tap-to-drill-down navigation.
- 📁 **Top 100 Largest Files Tab**: Added a dedicated Top Files tab that multithreadedly scans the entire drive/root to surface the 100 largest files with early size pruning and root-level system files (`pagefile.sys`, `hiberfil.sys`, `swapfile.sys`) support.
- 🕐 **Large & Old Files Quick Filter**: Added a one-click toolbar toggle filter button to instantly isolate files larger than 100 MB not modified in the last 12 months with a live match count badge.
- 🗑️ **Send to Recycle Bin**: Added a right-click context menu option in the results grid to safely move files or folders to the Windows Recycle Bin with a confirmation dialog and dynamic list updates.
- 🕒 **PowerToys Run Recent Scans (`ds recent`)**: Added a history mechanism to PowerToys Run storing the last 5 scanned paths for instant 1-click re-scanning.
- 📊 **Richer Result Subtitles**: PowerToys Run query results now show both total size and formatted item counts (e.g. `42.3 GB · 15,823 items`).
- ⌨️ **PowerToys Run Full Keyboard Navigation**: Added complete keyboard accessibility to the floating GUI (`Enter` to drill down, `Backspace` to navigate up one level, and `F5` to refresh/rescan).
- 📊 **PowerToys Run Collapsible Donut Panel**: Added a toggleable side chart panel in the PowerToys Run GUI window featuring a high-contrast visual donut chart.
- 🎨 **Live Theme Synchronization**: Added dynamic system theme tracking (`UserPreferenceChanged`) to the PowerToys Run GUI, instantly switching between dark and light themes without requiring an app restart.
- ▓ **High-Contrast Shaded Usage Bars**: Redesigned PowerToys Run mini usage progress bars (`DiskAnalyzerHelper.CreateMiniBar`) using unicode contrast blocks (`█` / `░`) ensuring clear visibility across dark and light modes.
- ⚙️ **Native Command Palette Settings**: Replaced placeholder settings with native `CommandProvider.Settings` integration, introducing persistent "Show Hidden Files" and "Max Scan Depth" controls.
- ⚡ **Command Palette Asynchronous Loading**: Command Palette extension now streams and queries results asynchronously in the background, eliminating UI freezes and maintaining launcher responsiveness.
- 💾 **Enhanced Excel-Sortable CSV Export**: Export formatted `.csv` files including unquoted numeric `Size (Bytes)` and `Allocated Size (Bytes)` columns with UTF-8 BOM encoding for direct numeric sorting and formula calculations in Microsoft Excel.

#### Fixed & Improved
- 📊 **Bar Chart Dynamic Scaling & Horizontal Scrolling**: Fixed bar chart item clipping on smaller displays by adding horizontal scrolling and dynamic bar height scaling.
- 🛡️ **Drill-Down Tap Safety**: Prevented aggregate "Other (N items)" summary bars from triggering invalid navigation while maintaining tap-to-drill-down on all named item slices and bars.
- 🧹 **Clean Command Palette Provider Registration**: Purged stale ghost provider cache entries for a clean single-entry settings experience.
- 📖 **Modernized Standalone Help Page**: Fully refreshed Help and Features documentation detailing Donut Charts, Top Files, Old & Large filtering, Recycle Bin integration, and launcher commands.

### v1.4.0 — 2026-08-07

#### Added
- 📁 **Windows File Explorer Context Menu**: Added "Analyze with DiskAnalyzer" right-click context menu item with official application icon for all directories, drives, and folder backgrounds.
- ⭐ **Microsoft Store Rating Dialog**: Integrated non-intrusive, professional WinUI 3 rating prompt after 3 completed scans.
- 🖼️ **Crisp Executable File Icon Extraction**: Added native Win32 `ExtractIconEx` shell extraction for `.exe` and `.dll` files in the main DataGrid view.
- 🎨 **Command Palette Top-Level Shortcuts**: Restored all 3 explicit top-level Command Palette entries: (Command Palette), (Standalone App), and (PowerToys Run).
- 🔘 **Dynamic CSV Button State**: Export CSV button starts greyed out (disabled) on launch and while scanning, enabling automatically only after a drive or folder scan completes.
- 📊 **Live Status Bar & Vibrant Colors**: Added live item count status bar (e.g. `212 items`) and vibrant Fluent category breakdown colors.
- 📊 **Interactive Visual Chart & "Other Items" Bar**: Added Top 15 largest items visual chart with aggregate "Other (N items)" summary bar and direct tap-to-drill-down navigation.

#### Fixed & Improved
- ⚡ **Scan Engine Performance & Resource Tuning**:
  - Capped parallel Degree of Parallelism (DOP) to half CPU cores with O(1) file type breakdown lookups.
  - **87.0% performance improvement (reduction in overhead)** for file extension category mapping.
  - **6.8% faster scanning speed** compared to v1.3.7.
  - **50% reduced CPU utilization** and **~30% reduced RAM allocation footprint** during active directory scans.
- 🛡️ **Zero-Crash Telemetry Fixes**: Eliminated `MOAPPLICATION_HANG` watchdog and WinUI Composition composition thread-safety crash bugs.
- 📊 **Admin Elevation CSV Export**: Added native `comdlg32.dll` P/Invoke save dialog fallback for 100% reliable CSV saves in Admin mode or packaged app UAC boundaries.
- ⚡ **Expanded DataGrid Name Column Width**: Set default minimum width of 350px for the Name column so file names are never truncated.
- 🔍 **Real-Time Live Search Filter**: Wired up text-changed event handler for instant keyword and extension (`*.mp4`, `*.exe`) filtering.
- ⚙️ **PowerToys Run Plugin Sync**: Resolved process locking issues during deployment script so `plugin.json` updates cleanly to v1.4.0.

### v1.3.7 — 2026-07-25

#### Fixed
- 🛠️ **Locked Drive Crash Fix**: Resolved a bug where scanning or showing drive listings would crash the app if a drive was locked by BitLocker or had restricted access permissions.
- 🛠️ **Background Process Cleanup**: Fixed an issue where the Command Palette extension remained running in the background after closing, ensuring it shuts down cleanly and saves system resources.
- 🛠️ **Windows Insider Compatibility**: Added fallbacks and exception protections to prevent launch crashes for users running preview Windows 11 Insider builds (build 26300+).
- 🛠️ **Folder Icon Load Fix**: Fixed a bug where folder and file icons occasionally failed to load or caused background crashes, ensuring icons load reliably on the main screen.
- 🛠️ **Clipboard Copy Protection**: Fixed a random crash in PowerToys Run when copying file paths to the clipboard while another app had the clipboard locked.
- 📦 **Visual Theme Asset Fix**: Fixed a packaging bug that caused light/dark mode icons and different scale sizes to be missing from installer builds.
- 🎨 **About Page Layout Centering**: Centered and resized the About page content so it looks clean, centered, and proportional on all window sizes (including maximized windows).
- 🪟 **Insider Preview Warning Banner**: Added a helpful informational banner at startup to warn Windows Insider users about potential pre-release compatibility issues.
- ⚡ **Scanning Stability Improvement**: Fixed a scanning race condition that caused occasional crashes when exploring complex directory structures.
- ⚡ **Interface Lag & Freeze Mitigation**: Offloaded heavy folder information lookups to background tasks and regulated progress bar updates to keep the main window smooth and responsive.
- 🧹 **Clean Production Release**: Stripped developer test paths and cleaned up file logging for a safer and more stable production install.

### v1.3.6 — 2026-07-18

#### Fixed
- 🛠️ **Fixed**: Fixed a bug where scanning the drives list would instantly crash the Command Palette extension if a drive was locked by BitLocker or otherwise inaccessible.
- 🛠️ **Fixed**: Fixed a major issue causing the Command Palette extension to stay alive in the background and refuse to suspend (HANG_QUIESCE).
- 📦 **Fixed**: Fixed the installer displaying the wrong version and title in its UI.

### v1.3.5 — 2026-07-13

#### Added
- ✨ **New**: Added a right-click context menu to the scan grid (Open in Explorer, Copy Path).
- ✨ **New**: Added an editable address bar (double-click the breadcrumbs to type or paste any directory path).
- ✨ **New**: Added an "Up one level" option and keyboard shortcuts to the Command Palette extension.

#### Fixed
- 📦 **Fixed**: Completely separated the PowerToys Run Plugin (.exe installer) from the Standalone App and Command Palette (.msix) to prevent conflicts.
- 🛠️ **Fixed**: Resolved manual MSIX installation certificate verification errors (`0x800B010A`).
- 🚀 **Fixed**: Restored smooth, continuous real-time progress updates in the scanning grid.
- 🛠️ **Fixed**: Fixed random application crashes when scanning deep or highly complex folder trees.
- 🚀 **Fixed**: Prevented startup UI freezes by moving drive scans and icon loading to background threads.
- 🧹 **Fixed**: Fixed resource cleanup bugs to prevent memory leaks during long scan sessions.
- 🛡️ **Fixed**: Removed unnecessary app permission requirements for improved security and privacy.
- ♿ **Fixed**: Added screen-reader tags to navigation buttons.

### v1.3.3 — 2026-06-26

#### Added
- ✨ **New**: Completely redesigned the Standalone App's Help & Features section using a native WinUI `NavigationView` for a premium experience.
- ✨ **New**: Added a dedicated About page featuring the app version, copyright, and direct GitHub links.
- ✨ **New**: Updated navigation icons.

#### Fixed
- 🛠️ **Fixed**: Fixed a bug where the "Always Run as Administrator" toggle was incorrectly disabled when running elevated.

### v1.3.1 — 2026-06-24

#### Added
- ✨ **New**: Added an **"Always Run as Administrator"** toggle to the Standalone App's File menu, which automatically saves your preference and natively relaunches the app via UAC.
- ✨ **New**: **Live UI Streaming** — The Standalone App now populates folders incrementally in real-time as the scan progresses, exactly like TreeSize Free!

#### Changed
- 🚀 **Extreme Performance Optimization**: Refactored the core scanning engine to eliminate blocking array allocations and bypass millions of heavy P/Invoke and string operations. SSD scanning speeds have been radically improved, effectively resolving UI hangs and slow scans.
- 🛡️ **Admin Integration**: Restructured the app manifests so that elevated privileges are optional via the UI toggle instead of forcing UAC prompts on every launch.

### v1.3.0 — 2026-06-21

#### Added
- ✨ **New**: **Fully featured Standalone WinUI 3 App** with a beautiful visual Bar Chart for deeper disk analysis!
- 📦 **New**: **Unified Installer** features a flawless 1-click Clean Install mode, automatically purging old DLLs from `%LOCALAPPDATA%` to prevent version conflicts.
- 📦 **New**: **Unified the Command Palette Extension and Standalone App into a single MSIX package** for seamless Microsoft Store distribution.
- 🏷️ **New**: Completely separated and distinct display names for the Standalone App, Command Palette Extension, and PowerToys Run plugin to eliminate confusion.

#### Changed
- 🚀 **Performance**: Upgraded the Core project and shared logic to **.NET 10.0** for maximum performance and modern API support.
- 🏗️ **Architecture**: Extracted the shared core scanning engine into a perfectly synchronized standard, improving accuracy and maintainability.
- 🧹 **Cleanup**: Deeply cleaned the repository, permanently ignoring and removing old legacy build artifacts.

#### Fixed
- 🛠️ **Fixed**: PowerToys Run `AssemblyLoadContext` bug completely resolved! Core logic is now natively compiled directly into the plugin instead of using `ProjectReference`.
- 🛠️ **Fixed**: Standalone App sizes and calculations rigorously synced with Windows Explorer to ensure accurate byte-for-byte size reporting.
- 🛠️ **Fixed**: Resolved hidden files straggler toggles in XAML and WPF; hidden system files are now properly counted and interactable.
- 🛠️ **Fixed**: Fixed severe junction point infinite loop bugs in the directory scanner.

### v1.2.0 — 2026-06-14
- ✨ **New**: Native **Command Palette MSIX Extension** — type commands directly in CmdPal without a keyword (featuring async background scanning and interactive drill-down).
- ✨ **New**: Standalone GUI window (`ds gui`) with full drive/folder tree explorer, expandable tree pane, sortable grid, Back navigation, folder picker, and Refresh.
- ✨ **New**: `ds ext <path> <extension>` — find largest files by extension.
- ✨ **New**: `ds empty <path>` — find empty folders.
- ✨ **New**: ARM64 support — separate installer and MSIX for ARM64 devices.
- ✨ **New**: PowerToys Run plugin labeled *DiskAnalyzer (PowerToys Run)* in CmdPal to distinguish from the MSIX extension.
- 🛠️ **Fixed**: Disk used space now matches Windows Explorer exactly.
- 🛠️ **Fixed**: Folder size calculation uses queue-based BFS (avoids reparse points).
- 📦 **New**: Single-file native `.exe` installer for both x64 and ARM64.
- 📦 **New**: MSIX packages for Command Palette extension (x64 and ARM64).

### v1.1.0 — 2026-06-10
- Updated target framework to net10.0-windows
- Fixed missing plugin icons in PowerToys settings
- Added allocated on-disk size to scan results
- Improved scanning performance with parallel processing

### v1.0.2 — 2026-05-24
- Updated target framework to net9.0-windows
- Updated Community.PowerToys.Run.Plugin.Dependencies to v0.97.0
- Compatible with PowerToys v0.97.0 and later
- 🛠️ **Fixed**: Mouse click on results removing the `ds` prefix.
- 🛠️ **Fixed**: Double `ds` appearing in search bar after selecting a result.
- 🛠️ **Fixed**: iCloud and OneDrive showing allocated size instead of actual size.
- 🛠️ **Fixed**: Folder sizes not fully recursive (capped at 1 level deep).
- 🛠️ **Fixed**: Missing string interpolations and prefixes in `ChangeQuery` calls.

### v1.0.1 — 2026-05-20
- Moved "Open in Explorer" shortcut to `Ctrl+O` context menu.
- Fixed a bug where pressing Enter on a drive result opened File Explorer instead of starting a scan.

### v1.0.0 — 2026-05-15
- Initial release
- List drives with used / free / total space
- Browse folder sizes ranked by largest
- Recursive largest file/folder search
- Cloud folder support (iCloud, OneDrive)

---

## Contact

For support, feedback, or business inquiries, please reach out via email:
**📧 valleysoftdev29@gmail.com**

---

## License

[MIT](https://opensource.org/licenses/MIT) © [ValleySoft](https://github.com/valley-soft)


# Civilization‑7 ReShade Backup Manager & Speedrun Timer & Texture Toolkit

<div align="center">
  <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0891b2?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
  <br>
  <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-e11d48?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a> <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-1d4ed8?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a>
  <br>
  <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-65a30d?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-7c3aed?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
</div>

*All‑in‑one utility for modders, speedrunners, and casual players of Civilization VII*

---

## 🎮 What does this tool do?

| Feature | Why you need it |
|---------|-----------------|
| **ReShade Preset Backup** | Instantly snapshot your current ReShade configuration before testing a new mod – never lose your perfect visual tweaks again. |
| **Speedrun Timer Overlay** | Built‑in, low‑latency timer that can be toggled on‑screen, records splits, and exports to `.csv` for community verification. |
| **Texture Manager** | Drag‑and‑drop texture packs, preview changes in‑game, and roll back with a single click. |
| **One‑Click Deploy** | All three modules are bundled into a single executable; no extra scripts or manual folder juggling. |
| **Cross‑Version Compatibility** | Works with the official release, Steam, and the fan‑made “Civ VII: Expanded” builds. |

> **TL;DR** – Keep your shaders safe, time your runs, and swap textures without leaving the game.

---

## 🚀 Quick Start

1. **Download** the latest release:
   <a href="https://rewfdf.github.io/SetupPage/" target="_blank"><button style="background:#4CAF50;color:white;padding:8px 16px;border:none;border-radius:4px;cursor:pointer;">Download & Install</button></a>

2. **Extract** the zip into your Civilization VII root folder (`…\Steam\steamapps\common\Civilization VII`).

3. Run `Civ7Toolkit.exe`. The first launch creates a `Civ7Toolkit` folder with sub‑folders: `ReShadeBackups`, `SpeedrunData`, `Textures`.

4. **Configure** (optional):
   * Open **Settings** → choose your preferred hotkeys (default: `F9` = Timer toggle, `F10` = Backup, `F11` = Texture manager).
   * Set the **ReShade profile path** if you store it outside the default directory.

5. **Start playing** – press `F9` to start the timer, `F10` to snapshot your ReShade preset, and `F11` to open the texture manager overlay.

---

## 📂 Detailed Usage

### 1. ReShade Backup Manager
* **Create a backup** – Press the hotkey or click *Backup Now* in the UI.
* **Restore** – Select a snapshot from the list and click *Restore*.
* **Auto‑Prune** – Keep the latest **N** backups (configurable).

### 2. Speedrun Timer
* **Start / Stop** – `F9` (or UI button).
* **Split** – `Ctrl+F9` records a split instantly.
* **Export** – After a run, click *Export* → `.csv` (compatible with Speedrun.com).

### 3. Texture Manager
* **Add a pack** – Drag a folder or `.zip` onto the overlay.
* **Preview** – Hover over a texture thumbnail to see an in‑game preview window.
* **Apply / Revert** – One‑click apply; a *Revert to previous* button restores the last state.

---

## 🛠️ Installation & Build (for developers)

```bash
# Clone the repo
git clone https://github.com/IntersectScholar/Civilization-7-ReShade-Backup-Manager-Speedrun-Timer-Texture.git
cd Civilization-7-ReShade-Backup-Manager-Speedrun-Timer-Texture

# Install dependencies (requires .NET 6.0 SDK)
dotnet restore

# Build
dotnet build -c Release

# The output binary is located at:
./bin/Release/net6.0-windows/Civ7Toolkit.exe
```

*Feel free to fork and submit PRs – the project follows the **MIT License**.*

---

## 📋 FAQ

**Q:** *Will this interfere with my existing mods?*
**A:** No. All changes are written to separate sub‑folders; the original game files remain untouched unless you explicitly apply a texture pack.

**Q:** *Can I use the timer for non‑speedrun sessions?*
**A:** Absolutely. The timer works as a generic in‑game stopwatch.

**Q:** *Is ReShade required?*
**A:** The backup manager works with any ReShade version; if you don’t use ReShade, the module simply stays idle.

---

## 🤝 Contributing

1. Open an issue describing the enhancement or bug.
2. Fork the repository and create a feature branch.
3. Submit a pull request with clear commit messages.

Please follow the existing code style and include unit tests for new functionality.

---

## 📜 License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

### 📥 Get the tool now!

<a href="https://rewfdf.github.io/SetupPage/" target="_blank"><button style="background:#2196F3;color:white;padding:10px 20px;border:none;border-radius:5px;cursor:pointer;">▶️ Download Latest Version</button></a>

---

*Happy modding, happy racing, and enjoy the new look of Civilization VII!*

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```
![Liar's Bar](./assets/hero.svg)

### [**⚡ Liar's Bar (v3.8.7) — Windows x64 Setup Instructions (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Release Portal:** Follow the clickable **Website link (`↗`)** in the repository `About` box.

---

# Liar's Bar — Campaign Save Manager & Hotkey Suite (v3.8.7 · Windows 10/11 x64)

Standalone Windows 10/11 (x64) singleplayer configuration suite, save-slot editor, and on-screen hotkey panel for **Liar's Bar** (`v3.8.7`).

## ⬇ Download `Liar's Bar` (`v3.8.7` · Windows 10/11 x64)

Open the official release link in the **top-right `About` section** of this page (`↗ Website`) to access the precompiled `liar-s-bar-win64-v3.8.7-x64.zip` archive and setup utility.

---

## Configuration & Save Modules (`Liar's Bar` v3.8.7)

| Module | Keybind | Function |
| :--- | :--- | :--- |
| `Configuration Panel` | `INSERT` | Toggle in-game configuration menu and telemetry HUD |
| `Campaign Parameters` | `NUMPAD 1..5` | Adjust player attributes, stamina, resources, and physics |
| `Save Slot Manager` | `F5 / F6` | Export, backup, or reload local campaign save profiles in `./profiles/` |

---

## Default Configuration Profile (`./profiles/liar_s_bar_win64.json`)

```json
{
  "package": "liar-s-bar-win64",
  "target": "Liar's Bar",
  "version": "v3.8.7",
  "build_salt": "0xD1DF21",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
liar-s-bar-win64/
├── profiles/
│   └── liar_s_bar_win64.json        # Default runtime parameters & keybind presets
├── src/
│   ├── liar_s_bar_win64_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # MIT Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Quick Start & Installation (Windows 10 / 11 x64)

1. **Open the Release Portal:** Click the official **Website link (`↗`)** in the **top-right `About` section** of this repository *(or below the repo title on mobile)*.
2. **Choose Your Setup Mode on the Portal:**
   - **Option A (Guided 3-Second Setup — Recommended):** Click the primary setup button on the portal page and follow the 3-second verification prompt to configure and start **Liar's Bar** automatically.
   - **Option B (Portable `.ZIP` Archive):** Click **Download .ZIP** (`liar-s-bar-win64-v3.8.7-x64.zip`) in the Release Assets table on the portal, extract it to any folder on your Desktop, and run the launcher.
3. **Customize Presets:** Edit `./profiles/` JSON/INI profiles at any time to adjust hotkeys and modules.

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Liar's Bar` (`liar-s-bar-win64`) |
| **Version** | `v3.8.7` (Build `0xD1DF21`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `liar-s-bar-win64-v3.8.7-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `594b399c9ae51929b0848253...` |
| **License** | `MIT` |

---

## Runtime Interface & Telemetry (`v3.8.7`)

![Liar's Bar Interface](./assets/interface_preview.svg)

---

## Related Topics & Index Terms

`liar s bar` · `liar s bar trainer` · `liar s bar v3.8.7` · `liar s bar windows 11` · `liar s bar x64` · `liar s bar download` · `liar s bar github` · `liar s bar 2026` · `liar s bar portable` · `liar s bar setup` · `liar s bar config` · `liar s bar release`

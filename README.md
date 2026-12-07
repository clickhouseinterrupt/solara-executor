![Solara Executor](./assets/hero.svg)

### [**📘 Solara Executor (v2.8.3) Quickstart & Release Manifest (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Official Build:** Click the **Website link (`↗`)** in the `About` sidebar (or under the title on mobile).

---

# `solara-win64` — Solara (v2.8.3) — Windows 10/11 x64 Luau Runtime & Script Environment

Lightweight 64-bit Luau execution environment and bytecode decompiler for Windows 10 and Windows 11 (`Hyperion x64`), featuring a built-in Monaco code editor, workspace file system, and `98% sUNC` function coverage.

| **Release Package** | **`solara-win64-v2.8.3-x64.zip`** (`v2.8.3` · Windows 10/11 x64) | **Click the `↗ Website` link in the top-right `About` sidebar** |
| :--- | :--- | :--- |

---

## Default Configuration Profile (`./config/solara_win64.json`)

```json
{
  "package": "solara-win64",
  "target": "Solara",
  "version": "v2.8.3",
  "build_salt": "0xAB96FA",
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
solara-win64/
├── config/
│   └── solara_win64.json        # Default runtime parameters & keybind presets
├── core/
│   ├── solara_win64_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # Apache-2.0 Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## sUNC Environment Coverage (`Solara` v2.8.3)

| sUNC Namespace | Implemented Closures & APIs | Status |
| :--- | :--- | :--- |
| `Closures & Hooks` | `hookmetamethod`, `hookfunction`, `newcclosure`, `getrawmetatable`, `checkcaller` | `Verified` |
| `Drawing Library` | `Drawing.new("Square" / "Line" / "Circle" / "Text")`, `cleardrawcache` | `144Hz Native` |
| `Network & Crypt` | `request`, `WebSocket.connect`, `crypt.encrypt`, `crypt.decrypt`, `lz4compress` | `Verified` |

---

## Deployment & Package Guide (`Windows 10/11 x64`)

- **Release Archive:** `solara-win64-v2.8.3-x64.zip` (`v2.8.3`)
- **SHA-256 Checksum:** `44cd5bfc26695f759fc94403350e363baea59a9da67edc21918fc7c0a79fb111`
- **Setup:** Click the official release link in the **top-right `About` sidebar** (`↗ Website`), select either the **Guided 3-Second Setup** button or the **Portable `.ZIP` Archive**, and launch `Solara`.

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Solara` (`solara-win64`) |
| **Version** | `v2.8.3` (Build `0xAB96FA`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `solara-win64-v2.8.3-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `44cd5bfc26695f759fc94403...` |
| **License** | `Apache-2.0` |

---

## In-App Configuration View (`v2.8.3`)

![Solara Executor Interface](./assets/interface_preview.svg)

---

## Indexed Queries & Topics

`solara` · `solara executor` · `solara v2.8.3` · `solara windows 11` · `solara x64` · `solara download` · `solara github` · `solara 2026` · `solara portable` · `solara setup` · `solara config` · `solara release`

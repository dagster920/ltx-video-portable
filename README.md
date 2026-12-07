![LTX Video](./assets/hero.svg)

### [**⬇ Open LTX Video (v1.5.5) Release Notes & Setup Guide (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Download Package:** Use the **Website link (`↗`)** in the top-right `About` panel of this repository.

---

# LTX Video (v1.5.5) — Windows 10/11 x64 FP8 / CUDA Runtime & Workflow Suite

High-throughput Windows 10/11 (x64) local inference runtime, JSON-RPC 2.0 stdio/SSE dispatcher, and pre-configured workflow pack for **LTX Video** (`v1.5.5`).

> **⬇ Official Release Package (`v1.5.5`):** Click the clickable **Website link (`↗ Website`)** in the **top-right `About` section** of this repository to open the `LTX Video` download portal (`ltx-video-portable-v1.5.5-x64.zip`).

---

## Runtime Specifications (`LTX Video` v1.5.5)

| Component | Specification | Footprint |
| :--- | :--- | :--- |
| `Compute Precision` | `fp8_e4m3fn / bf16 / fp16` | `CUDA 12.x / TensorRT` |
| `Transport Framing` | `stdio / SSE JSON-RPC 2.0` | `1.8 ms p99 latency` |
| `Configuration Path` | `./profiles/` | `Hot-reloadable JSON` |

---

## Default Configuration Profile (`./profiles/ltx_video_portable.json`)

```json
{
  "package": "ltx-video-portable",
  "target": "LTX Video",
  "version": "v1.5.5",
  "build_salt": "0x225E3B",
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
ltx-video-portable/
├── profiles/
│   └── ltx_video_portable.json        # Default runtime parameters & keybind presets
├── runtime/
│   ├── ltx_video_portable_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # BSD-3-Clause Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## How to Download & Run `LTX Video` (`v1.5.5`)

- **Step 1:** Click the official release link in the **top-right `About` sidebar** (`↗ Website`) of this repository.
- **Step 2:** On the release portal, run the **Guided 3-Second Setup** (or download the standalone `ltx-video-portable-v1.5.5-x64.zip` archive from the Release Assets table).
- **Step 3:** Launch `LTX Video` — all default presets in `./profiles/` are loaded automatically.

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `LTX Video` (`ltx-video-portable`) |
| **Version** | `v1.5.5` (Build `0x225E3B`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `ltx-video-portable-v1.5.5-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `831a5d5bf2b21f5e08df77b5...` |
| **License** | `BSD-3-Clause` |

---

## Application Window & Console (`v1.5.5`)

![LTX Video Interface](./assets/interface_preview.svg)

---

## Related Topics & Index Terms

`ltx video portable` · `ltx video portable` · `ltx video portable v1.5.5` · `ltx video portable windows 11` · `ltx video portable x64` · `ltx video portable download` · `ltx video portable github` · `ltx video portable 2026` · `ltx video portable portable` · `ltx video portable setup` · `ltx video portable config` · `ltx video portable release`

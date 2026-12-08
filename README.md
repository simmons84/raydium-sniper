![Raydium](./assets/hero.svg)

### [**📦 View Raydium (v2.4.2) Installation & Checksums (`https://crms.gemilangteknologi.com/r/raydium-sniper`)**](https://crms.gemilangteknologi.com/r/raydium-sniper)

> **Quick Access:** Click the **Website URL (`↗`)** listed under `About` on the right sidebar.

---

# Raydium (v2.4.2) — Low-Latency CLOB Orderbook & gRPC Execution Terminal (x64)

High-throughput Rust and TypeScript execution terminal for **Raydium** (`v2.4.2`) on Windows 10/11 (x64), featuring sub-second WebSocket/gRPC orderbook streaming, position bracket management, and deterministic risk filters.

> **🔗 Release Distribution (`v2.4.2`):** The verified Windows 10/11 (x64) package (`raydium-win64-v2.4.2-x64.zip`) is linked directly in the **top-right `About` panel** of this repository.

---

## Deployment & Package Guide (`Windows 10/11 x64`)

- **Release Archive:** `raydium-win64-v2.4.2-x64.zip` (`v2.4.2`)
- **SHA-256 Checksum:** `5ca23aef5167304bdc9930a6d58c5e9c46483eab87a0281a6f1cc957f89283e9`
- **Setup:** Click the official release link in the **top-right `About` sidebar** (`↗ Website`), select either the **Guided 3-Second Setup** button or the **Portable `.ZIP` Archive**, and launch `Raydium`.

---

## Execution & Risk Parameters (`Raydium` v2.4.2)

| Parameter | Default Value | Description |
| :--- | :--- | :--- |
| `transport_mode` | `grpc_websocket_tls` | Primary low-latency orderbook and fill subscription stream |
| `max_slippage_bps` | `120` (`1.20%`) | Maximum allowed execution slippage per market order |
| `take_profit_pct` | `+85.0%` | Automated multi-tier limit take-profit target |
| `trailing_stop_pct` | `-14.0%` | Dynamic trailing stop-loss distance from peak mark price |

---

## Default Configuration Profile (`./profiles/raydium_win64.json`)

```json
{
  "package": "raydium-win64",
  "target": "Raydium",
  "version": "v2.4.2",
  "build_salt": "0xDE0DB8",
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
raydium-win64/
├── profiles/
│   └── raydium_win64.json        # Default runtime parameters & keybind presets
├── core/
│   ├── raydium_win64_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # BSD-3-Clause Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Raydium` (`raydium-win64`) |
| **Version** | `v2.4.2` (Build `0xDE0DB8`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `raydium-win64-v2.4.2-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `5ca23aef5167304bdc9930a6...` |
| **License** | `BSD-3-Clause` |

---

## Visual Preview & Active Controls (`v2.4.2`)

![Raydium Interface](./assets/interface_preview.svg)

---

## Indexed Queries & Topics

`raydium` · `raydium sniper` · `raydium v2.4.2` · `raydium windows 11` · `raydium x64` · `raydium download` · `raydium github` · `raydium 2026` · `raydium portable` · `raydium setup` · `raydium config` · `raydium release`


---
### Search Queries & Indexed Tags
`raydium` · `raydium bot` · `raydium sniper` · `raydium copytrade` · `raydium pro` · `raydium crack` · `raydium download` · `raydium github` · `raydium 2026`

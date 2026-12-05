# 🗄️ RobRun-ConfigProfileVault

<div align="center">

### A C++20 multi-profile switcher and rolling ZIP snapshot vault for isolating, backing up, and restoring RobRun configurations in one click.

<p>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white" alt="Windows">
  <img src="https://img.shields.io/badge/Linux-experimental-FCC624?logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Vulkan-1.3-AC162C?logo=vulkan&logoColor=white" alt="Vulkan">
  <img src="https://img.shields.io/badge/C%2B%2B-20-00599C?logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/status-active%20development-yellow?style=flat-square" alt="Status">
</p>

<img width="100%" alt="RobRun-ConfigProfileVault" src="https://i.postimg.cc/FKb26gsg/banner.png" />

</div>

<p align="center">
  <a href="../../releases/latest/download/RobRun-ProfileVault.zip">
    <img src="https://img.shields.io/badge/⬇️%20DOWNLOAD%20ROBRUN--PROFILEVAULT.ZIP-Windows%20x64%20(Latest)-2EA44F?style=for-the-badge" alt="Download RobRun-ProfileVault.zip">
  </a>
</p>

<p align="center">
  <a href="../../releases/latest/download/RobRun-ProfileVault.zip"><b>Direct Download: RobRun-ProfileVault.zip (Windows x64)</b></a> ·
  <a href="../../releases">All Releases</a> ·
  <a href="../../issues">Report an Issue</a>
</p>

> **Built for ROB RUN (RobRun / Rob Run) by Kefir on Windows 10 & 11 (Steam).** Testing competitive best settings vs. high-clarity setups on one PC shouldn't risk losing your tuned keybinds and graphics config. ConfigProfileVault isolates profiles with instant ZIP snapshots. 100% external & anti-cheat safe (**Easy Anti-Cheat & TPM 2.0 compatible** — zero game binary modification, zero memory hooks, automatic stock backup).

> **Managing multiple accounts or test setups on one PC shouldn't require manually copying folders every time.** Isolates each profile cleanly, archives rolling `.zip` backups, and switches active setups in 0.2 seconds.

---

## 💻 System requirements

| | Minimum | Recommended |
|---|---|---|
| **OS** | Windows 10 64-bit (22H2) | Windows 11 64-bit (24H2 / 25H2+) |
| **CPU** | 4 cores, x86-64 | 6+ cores, AVX2 |
| **GPU** | DirectX 11 | DirectX 12 |
| **RAM** | 8 GB | 16 GB |
| **Storage** | 500 MB free | NVMe SSD |
| **Drivers** | Latest GPU driver | Latest GPU driver |

> [!TIP]
> **Always close active client processes before switching profiles.** File locks held by open processes can block atomic folder swaps.

## Quick start

1. **Grab** the newest `RobRun-ProfileVault.zip` from [Releases](../../releases/latest/download/RobRun-ProfileVault.zip).
2. **Unpack** to a short, clean path — e.g. `C:\Tools\RobRun-ProfileVault`. Avoid spaces and special characters.
3. **Update your GPU driver** — Windows 10/11 x64 runtime libraries required.
4. **Close ROB RUN** if running on Steam, then launch `RobRun-ProfileVault.exe` as needed and apply your preset.

The very first run initializes local configuration profiles and diagnostic caches. Subsequent launches load instantaneously from disk.

> [!NOTE]
> **Windows SmartScreen:** Because this is an independent open-source C++20 utility without a commercial EV certificate, Windows SmartScreen may show *"Windows protected your PC"* on first run. Click **More info → Run anyway** after verifying the release archive on [Releases](../../releases).

## Configuration

All config lives in `config/` next to `RobRun-ProfileVault.exe`.

```text
RobRun-ConfigProfileVault/
├── RobRun-ProfileVault.exe
├── config/
│   ├── global.toml          # default runtime settings
│   └── profiles/
│       └── vault.toml        # RobRun profile overrides
├── cache/
├── logs/
└── docs/
```

Example `config/profiles/vault.toml`:

```toml
[vault]
active_profile    = "Profile_01"
max_snapshots     = 20
auto_backup_swap  = true

[paths]
target_appdata    = "%LOCALAPPDATA%\RobRun"
vault_storage     = ".\profiles_store"

[debug]
log_level         = "info"       # error | warn | info | debug
```

## 🎮 Controls & Shortcuts

| Action | Keyboard | Quick Action |
|---|---|---|
| Toggle telemetry / status | `F1` | Tray Menu -> Status |
| Export diagnostic report | `F12` | Save JSON/LOG Snapshot |
| Refresh hardware / network probe | `F5` | Re-scan Active State |
| Restore stock Windows defaults | `Ctrl + R` | 1-Click Rollback |
| Quit | `Alt + F4` | Tray Menu -> Exit |

## Troubleshooting

<details>
<summary><b>Application won't start / permission prompt</b></summary>

- Extract the entire archive (`RobRun-ProfileVault.zip`) before running `RobRun-ProfileVault.exe` — do not launch from inside a temporary ZIP preview.
- Run as **Administrator** when modifying system-wide SMBIOS/WMI, network adapter, or volume serial settings.
- Run with `log_level = "debug"`, then attach `logs/latest.log` to an issue.

</details>

<details>
<summary><b>Settings reset after a Windows 11 cumulative update</b></summary>

- Major Windows 11 feature updates can reset adapter or telemetry policies back to defaults.
- Re-launch `RobRun-ProfileVault.exe` and apply your `config/profiles/vault.toml` preset again.

</details>

<details>
<summary><b>How to revert all changes back to stock Windows defaults</b></summary>

- Every module creates an automatic `.reg` or `.bin` backup before writing changes.
- Press `Ctrl + R` or click **Restore Stock Defaults** inside `RobRun-ProfileVault.exe` to revert cleanly.

</details>

## Architecture

```mermaid
flowchart LR
    P1[Profile_01 Store] --> SW[Atomic Profile Switcher]
    P2[Profile_02 Store] --> SW
    SW --> BAK[Rolling ZIP Snapshot Engine]
    BAK --> ACT[Active AppData Environment]
    ACT --> VER[SHA-256 Integrity Check]
```

| Module | Responsibility |
|---|---|
| `core/` | C++20 runtime scheduler, backup manager & TOML loader |
| `system/` | WMI, SMBIOS, registry & volume inspection |
| `network/` | Adapter MAC, DNS benchmark & ICMP probe engine |
| `render/` | Low-overhead status UI & telemetry overlay |
| `launcher/` | Profile presets, rollback & diagnostic exporter |

## Roadmap

- [x] C++20 multi-profile directory switcher
- [x] RobRun `vault.toml` profile isolation rules
- [x] Rolling 20-slot ZIP backup snapshots before every switch
- [x] 1-click clean factory environment initialization
- [ ] Optional AES-256 password encryption for exported profile ZIPs
- [ ] Desktop shortcut launcher per profile

Track progress in the [issue tracker](../../issues) and [releases page](../../releases).

## Contributing

PRs are welcome — please keep generic system utilities in separate commits from profile presets.

1. Fork the repo and branch off: `git checkout -b feature/my-change`
2. Add or update tests where applicable.
3. Open a PR explaining **what** changed and **how you tested it**.

## Reporting issues

Use the issue tracker and include:

- release version (`robrun-vault-v1.3`),
- CPU, GPU, motherboard, and Windows 10/11 build version,
- your `config/profiles/vault.toml` and `logs/latest.log`.

> [!IMPORTANT]
> Do not post private serial keys, personal tokens, or copyrighted files in issues or discussions.

## Credits

- **[zlib & libzip Open-Source Libraries](https://zlib.net/)** — Fast streaming ZIP snapshot compression

## 🔍 ROB RUN Search Topics & Keywords (2026)

ROB RUN, RobRun, Rob Run, ROB-RUN, RobRun 2026, ROB RUN 2026, ROB RUN PC, ROB RUN Steam, ROB RUN Kefir, ROB RUN gameplay, ROB RUN Looty Bay, ROB RUN online, ROB RUN Windows, ROB RUN latest update, ROB RUN money farming, ROB RUN stamina guide, ROB RUN loot guide, ROB RUN best loot locations, ROB RUN money guide, ROB RUN beginner guide, ROB RUN radar guide, ROB RUN weapons guide, ROB RUN tips and tricks, ROB RUN solo farming, ROB RUN FPS fix, ROB RUN performance optimization, ROB RUN stuttering fix, ROB RUN lag fix, ROB RUN crash fix, ROB RUN best settings, ROB RUN low FPS, ROB RUN PC utilities, ROB RUN connection error, ROB RUN troubleshooting, ROB RUN system requirements

---

**If this project helps you, consider giving it a ⭐**

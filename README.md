# 💾 RobRun-SSDStorageMover

<div align="center">

### A C++20 NTFS Directory Junction migrator that moves multi-gigabyte game and shader cache folders onto secondary NVMe drives without breaking paths.

<p>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white" alt="Windows">
  <img src="https://img.shields.io/badge/Linux-experimental-FCC624?logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Vulkan-1.3-AC162C?logo=vulkan&logoColor=white" alt="Vulkan">
  <img src="https://img.shields.io/badge/C%2B%2B-20-00599C?logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/status-active%20development-yellow?style=flat-square" alt="Status">
</p>

<img width="100%" alt="RobRun-SSDStorageMover" src="https://i.postimg.cc/CKnvwvcT/banner.png" />

</div>

<p align="center">
  <a href="../../releases/latest/download/RobRun-SSDMover.zip">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./button2.svg">
      <img src="./button2.svg" alt="Download RobRun-SSDMover" width="340">
    </picture>
  </a>
</p>

<p align="center">
  <a href="../../releases/latest/download/RobRun-SSDMover.zip"><b>Direct Download: RobRun-SSDMover.zip (Windows x64)</b></a> ·
  <a href="../../releases">All Releases</a> ·
  <a href="../../issues">Report an Issue</a>
</p>

> **Reclaim 100+ GB on your boot drive without uninstalling or redownloading a single file.** Copies directories with hash verification and links the original path transparently via `mklink /J`.

---

## 💻 System requirements

| | Minimum | Recommended |
|---|---|---|
| **OS** | Windows 10 64-bit (22H2) | Windows 11 64-bit (24H2 / 25H2+) |
| **CPU** | 4 cores, x86-64 | 6+ cores, AVX2 |
| **GPU** | DirectX 11 | DirectX 12 |
| **RAM** | 8 GB | 16 GB |
| **Storage** | Target SSD > Source Folder | NVMe SSD (NTFS) |
| **Drivers** | Latest GPU driver | Latest GPU driver |

> [!TIP]
> **Both source and destination drives must be formatted as NTFS.** Windows Directory Junctions (`IO_REPARSE_TAG_MOUNT_POINT`) are native to NTFS.

## Quick start

1. **Grab** the newest `RobRun-SSDMover.zip` from [Releases](../../releases/latest/download/RobRun-SSDMover.zip).
2. **Unpack** to a short, clean path — e.g. `C:\Tools\RobRun-SSDMover`. Avoid spaces and special characters.
3. **Verify Windows 10/11 x64 runtime** — keep your GPU and OS drivers current.
4. **Launch** `RobRun-SSDMover.exe`.

The very first run initializes local configuration profiles and diagnostic caches. Subsequent launches load instantaneously from disk.

> [!NOTE]
> **Windows SmartScreen:** Because this is an independent open-source C++20 utility without a commercial EV certificate, Windows SmartScreen may show *"Windows protected your PC"* on first run. Click **More info → Run anyway** after verifying the release archive on [Releases](../../releases).

## Configuration

All config lives in `config/` next to `RobRun-SSDMover.exe`.

```text
RobRun-SSDStorageMover/
├── RobRun-SSDMover.exe
├── config/
│   ├── global.toml          # default runtime settings
│   └── profiles/
│       └── storage.toml        # RobRun profile overrides
├── cache/
├── logs/
└── docs/
```

Example `config/profiles/storage.toml`:

```toml
[migration]
verify_file_hashes = true
create_ntfs_junction = true
cleanup_source_after = true

[safety]
min_target_free_gb = 20

[debug]
log_level          = "info"      # error | warn | info | debug
```

## 🎮 Controls & Shortcuts

| Action | Keyboard | Quick Action |
|---|---|---|
| Toggle overlay / status | `F1` | Tray Menu -> Status |
| Export diagnostic snapshot | `F12` | Save JSON/LOG Report |
| Refresh active telemetry | `F5` | Re-scan System State |
| Restore stock Windows defaults | `Ctrl + R` | 1-Click Rollback |
| Quit | `Alt + F4` | Tray Menu -> Exit |

## Troubleshooting

<details>
<summary><b>Application won't start / permission prompt</b></summary>

- Extract the entire archive (`RobRun-SSDMover.zip`) before running `RobRun-SSDMover.exe` — do not launch from inside a temporary ZIP preview.
- Run as **Administrator** when applying system-wide registry, network adapter, or process affinity rules.
- Run with `log_level = "debug"`, then attach `logs/latest.log` to an issue.

</details>

<details>
<summary><b>Settings reset after a Windows 11 cumulative update</b></summary>

- Major Windows 11 feature updates can reset display, power, or network policies back to defaults.
- Re-launch `RobRun-SSDMover.exe` and apply your `config/profiles/storage.toml` preset again.

</details>

<details>
<summary><b>How to revert all changes back to stock Windows defaults</b></summary>

- Every module creates an automatic `.reg` or `.bin` backup before writing changes.
- Press `Ctrl + R` or click **Restore Stock Defaults** inside `RobRun-SSDMover.exe` to revert cleanly.

</details>

## Architecture

```mermaid
flowchart LR
    SRC[C:\Games\HeavyFolder] --> CPY[Multi-Threaded Block Copy]
    CPY --> VRF[Byte & Hash Verification]
    VRF --> JNC[NTFS Junction Link at C:\Path]
    JNC --> DST[D:\NVMeGames\HeavyFolder]
```

| Module | Responsibility |
|---|---|
| `core/` | C++20 runtime scheduler, backup manager & TOML loader |
| `system/` | Win32 telemetry, hardware & registry inspection |
| `render/` | Low-overhead status UI & layered overlay |
| `launcher/` | Profile presets, rollback & diagnostic exporter |

## Roadmap

- [x] C++20 runtime core and CI builds
- [x] RobRun `config/profiles/storage.toml` preset profile
- [x] Automatic backup snapshot before applying system changes
- [x] 1-click rollback to stock Windows defaults
- [ ] Expanded multi-monitor & handheld PC profile presets
- [ ] Automated post-Windows-Update verification check

Track progress in the [issue tracker](../../issues) and [releases page](../../releases).

## Contributing

PRs are welcome — please keep generic system utilities in separate commits from profile presets.

1. Fork the repo and branch off: `git checkout -b feature/my-change`
2. Add or update tests where applicable.
3. Open a PR explaining **what** changed and **how you tested it**.

## Reporting issues

Use the issue tracker and include:

- release version (`robrun-ssd-v1.2`),
- CPU, GPU, and Windows 10/11 build version,
- your `config/profiles/storage.toml` and `logs/latest.log`.

> [!IMPORTANT]
> Do not post private serial keys, personal tokens, or copyrighted files in issues or discussions.

## Credits

- **[Microsoft Win32 & DirectX Documentation](https://learn.microsoft.com/en-us/windows/win32/)** — Windows system, graphics, and networking APIs
- **[Khronos Vulkan & ImGui](https://www.vulkan.org/)** — Hardware-accelerated overlay and telemetry rendering

---

**If this project helps you, consider giving it a ⭐**

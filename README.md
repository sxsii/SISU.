# SISU

**A cross-platform desktop utility for application prioritisation and system performance monitoring.**

Built as my BSc Computing final year project at Covenant University: *"Development of a Computer System Utility Program for Application Prioritisation and System Performance Monitoring."*



## What it does

SISU watches CPU, memory, process activity, and hardware sensors in real time, then adjusts process priorities using a dual-strategy prioritisation engine so the apps you choose stay responsive.

## Features

- **Live monitoring:** 60-second rolling graph and per-core CPU bars
- **History:** 1h to 24h area charts drawn from SQLite
- **Process manager:** sortable, searchable table with a right-click context menu
- **Safety guard:** protected system processes cannot be modified
- **Optimisation profiles:** rule engine with JSON-persisted profiles
- **Auto-profiles:** activate automatically based on the foreground window
- **Logging and alerts:** SQLite event and snapshot logging with an alerts panel
- **GPU monitoring:** via WMI on Windows
- **Desktop integration:** system tray, auto-launch on startup, dark/light mode
- **Installers:** NSIS and MSI builds

## Results

Measured on a single test machine (Windows):

| Metric | Result |
| --- | --- |
| Latency reduction | 42.6% |
| CPU allocation improvement | 90.7% |
| SISU CPU overhead | 0.4% |
| SISU RAM footprint | 18 MB |

Backed by 28 unit tests.

## Tech stack

| Layer | Technology |
| --- | --- |
| Backend | Rust, Tauri v2, `sysinfo` |
| Frontend | React, TypeScript, Vite |
| Storage | SQLite, JSON (profiles) |

## Getting started

### Prerequisites

- [Node.js](https://nodejs.org/) (LTS)
- [Rust](https://www.rust-lang.org/tools/install)
- [Tauri v2 prerequisites](https://v2.tauri.app/start/prerequisites/) for your OS

### Run in development

```bash
git clone https://github.com/sxsii/SISU.git
cd SISU
npm install
npm run tauri dev
```

### Build installers

```bash
npm run tauri build
```

Installers are written to `src-tauri/target/release/bundle/`.

## Project structure

```
SISU/
├── src/          # React + TypeScript frontend
├── src-tauri/    # Rust backend (Tauri)
└── public/       # Static assets
```

## Limitations

- Developed and tested primarily on Windows, on a single hardware configuration
- macOS and Linux builds are not yet validated

## Roadmap

- Multi-platform distribution (macOS via GitHub Actions CI)
- Testing across a wider range of hardware
- Generally way more awesomeness packed in the little application (do you really want to put this in an official-esque description)

## Author

**Pentho Segla**, BSc Computing, Covenant University<br>Supervisor: Dr. Olamma U. Iheanatu

## License

GNU GPL-3.0 License.


<!-- you'll never see this. it's for my eyes only. hahahahahaha -->

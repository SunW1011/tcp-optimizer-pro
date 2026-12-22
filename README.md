[Tiếng Việt](README.vi.md)

# Sun Network Manager

Sun Network Manager is a root TCP and packet-queue tuning module for Android (KernelSU and Magisk) paired with a native Jetpack Compose Companion app. The C11 Netlink daemon reads back live kernel state to the Companion app, restores every modified sysctl and qdisc on pause, disable, or uninstall, and detects external overrides instead of fighting Android or other tools.

## Features

- **Operating modes.** Switch between `Auto`, `Gaming`, `High Speed`, `Streaming`, and `Power Save`. `High Speed` expands the TCP send queue for bulk transfers; optional background `Auto` adapts while the screen is on.
- **TCP, queue, and route tuning.** Configure congestion control (`bbr3`, `bbr`, `cubic`, `westwood`, `reno` depending on kernel support), qdisc (`fq`, `fq_codel`, `cake`, `pie`, `fq_pie`), and initial TCP windows (`CWND`/`RWND`) separately for Wi-Fi and mobile data. Optional IPv4 TTL override snapshots the boot default and restores it automatically.
- **Per-app and per-Wi-Fi rules.** Assign custom modes to up to 256 apps (including 1-tap assignment from `Recent apps`) and save up to 16 per-SSID/BSSID Wi-Fi overrides directly from the Wi-Fi detail sheet or Auto-Tune.
- **Protection guards.** Automatic backoff and deferral for battery temperature (CPU, GPU and Wi-Fi temperatures are telemetry only), low battery (`5%–50%` unplugged), Hotspot/Tethering, active VPN and Dual Wi-Fi routes, weak Wi-Fi/cellular signal, and handover-only VoWiFi calls. Opt-in Gaming Wi-Fi low-latency lease uses a journal-backed release on exit, screen off, pause, or disconnect. While the lease is active, the daemon checks battery temperature and Eco eligibility once a second.
- **Network Lab.** Run `Ping`, `Bufferbloat` (`A+` to `D` with idle/loaded latency and HTTP throughput), `Auto-Tune` (`Balanced`, `Gaming`, `Throughput` presets with automatic rollback on cancel or route change), and `DNS speed` (TCP port `853` connect timing across Cloudflare, Google, Quad9, AdGuard, and Control D with 1-tap Private DNS apply and undo). Includes automatic `Before -> After` diffs, 1-tap summary copy, and 50-session local history.
- **Quick controls and backups.** Quick Settings tile (`Pause / Resume` or `Cycle modes`), launcher shortcuts (`DNS speed`, `Auto-Tune`, `Diagnostics`), and selective JSON export/merge-import (full config, app rules only, or Wi-Fi profiles only, with optional SSID anonymization and undo).

## Architecture and safety

- **Zero-permission Companion app.** Release APKs declare `0` Android `<uses-permission>` entries (verified at build time with `aapt2`). The app does not request internet or storage permissions; backups and reports use Android's Storage Access Framework.
- **Local IPC.** The Companion app communicates with `tcp_daemon` exclusively over an app-owned authenticated Unix domain socket and a `16 KiB`-aligned ARM64 JNI bridge.
- **Owner-scoped execution.** Companion runs only under the Android owner user (`user 0`). Secondary users and work profiles are unsupported.
- **Reversible state and conflict tracking.** Pausing, disabling, or uninstalling restores module-owned settings. If Android or another tool modifies a value first, the daemon leaves it intact and reports a conflict.

## Requirements

- Rooted ARM64 Android device running Android 8.0 (API 26) or later.
- KernelSU, KernelSU Next, or Magisk.
- Available TCP congestion control algorithms and qdiscs depend on your device kernel.

## Installation

1. Download the module ZIP and verify its SHA-256 checksum against `SHA256SUMS` from the same release.
2. Flash the ZIP in KernelSU or Magisk and reboot. The module installs the Companion app after boot.
3. Tap the module's **Action** button to retry Companion installation or open the app. If Action returns code 4 after 10 seconds, the operation can finish in the background. Open Companion from the launcher to check the result.

[Download the latest release](https://github.com/SunW1011/tcp-optimizer-pro/releases/latest)

## Known limits and idle behavior

- **VPN and Dual Wi-Fi.** Active VPN tunnels defer initial TCP window (`CWND`/`RWND`) changes and block Private DNS modifications. When two Wi-Fi interfaces carry active routes, Wi-Fi `CWND`/`RWND` tuning is deferred until the connection settles.
- **Driver-managed MQ.** On kernels where the Wi-Fi or cellular driver owns the root multiqueue (`mq`) handle, the daemon keeps the root handle in place and narrows live trials to verified leaf qdiscs. Displayed queues may differ from a requested non-`mq` qdisc.
- **Qualcomm IPA.** Control interfaces such as `rmnet_ipa0` are excluded from managed queue inventory.
- **Settled idle (`0 Hz`).** With Companion closed, no active sampling, and no pending work, `tcp_daemon` blocks in `epoll_wait` without periodic polling (`0 Hz`). Network events wake it; locked-idle AOD pulses coalesce without waking tuning loops.

## Diagnostics and bug reports

Open **Tools → Logs** for day-grouped mode changes, guard transitions, and apply results with `All`, `Mode`, `Network`, and `Errors` filters. Open **Diagnostics** for live kernel readback, passive **Network health** counters (Wi-Fi roams, handovers, drops, Signal Guard, VoWiFi Guard), and privacy-filtered report exports. Enable debug logging (`snm-debug.log`) when reproducing daemon issues.

From a root shell, you can verify applied state directly by comparing `cat /dev/.tcp_optimizer/status.json` with `tc qdisc show` on the active interface.

When filing an issue, include the module version, device model, Android and kernel versions, and an exported diagnostic report. [Report an issue](https://github.com/SunW1011/tcp-optimizer-pro/issues)

[Tiếng Việt](README.vi.md)

# Sun Network Manager

Sun Network Manager tunes TCP and packet queues on rooted Android devices. The Companion app shows what the kernel actually applied.

## Features

- **Operating modes.** Switch between `Auto`, `Gaming`, `High Speed`, `Streaming`, and `Power Save`. `High Speed` expands the TCP send queue for bulk transfers. Optional background `Auto` adapts while the screen is on.
- **TCP, queue, and route tuning.** Configure congestion control (`bbr3`, `bbr`, `cubic`, `westwood`, `reno` depending on kernel support), qdisc (`fq`, `fq_codel`, `cake`, `pie`, `fq_pie`), and initial TCP windows (`CWND`/`RWND`) separately for Wi-Fi and mobile data. Optional IPv4 TTL override snapshots the boot default and restores it automatically.
- **Per-app and per-Wi-Fi rules.** Assign custom modes to up to 256 apps (including 1-tap assignment from `Recent apps`) and save up to 16 per-SSID/BSSID Wi-Fi overrides directly from the Wi-Fi detail sheet or Auto-Tune.
- Battery heat, low charge (5%–50% while unplugged), tethering, weak signal and Wi-Fi calling during handover can limit tuning. CPU, GPU and Wi-Fi temperatures are for monitoring. Gaming can temporarily request low-latency Wi-Fi when Android exposes its state. The daemon checks battery temperature and power saving every second during this request.
- **Network Lab.** Run `Ping`, `Bufferbloat` (`A+` to `D` with idle/loaded latency and HTTP throughput), `Auto-Tune` (`Balanced`, `Gaming`, `Throughput` presets with automatic rollback on cancel or route change), and `DNS speed` (TCP port `853` connect timing across Cloudflare, Google, Quad9, AdGuard, and Control D with 1-tap Private DNS apply and undo). Includes automatic `Before -> After` diffs, 1-tap summary copy, and 50-session local history.
- **Quick controls and backups.** Quick Settings tile (`Pause / Resume`, `Cycle modes` or `Mode picker`), launcher shortcuts (`DNS speed`, `Auto-Tune`, `Diagnostics`), and selective JSON export/merge-import (full config, app rules only, or Wi-Fi profiles only, with optional SSID anonymization and undo).

## Architecture and safety

- The release app requests no Android permissions. Backups and reports use the Android document picker.
- The app checks that its local peer runs as root. The daemon checks the app’s identity and APK signing certificate. Network measurements use the device’s connection through the daemon. The ARM64 native libraries support 16 KiB pages.
- **Owner-scoped execution.** Companion runs only under the Android owner user (user 0). Secondary users and work profiles are unsupported.
- On pause, disable or removal, the daemon tries to restore settings it still owns. External changes, unreadable records or missing kernel access can leave recovery incomplete. Check Diagnostics before retrying.

## Requirements

- Rooted ARM64 Android device running Android 8.0 (API 26) or later.
- KernelSU, KernelSU Next or Magisk. The installer recognizes APatch, but its full installation and removal cycle remains unverified.
- Available TCP congestion control algorithms and qdiscs depend on your device kernel.

## Installation

1. Download the module ZIP and verify its SHA-256 checksum against `SHA256SUMS` from the same release.
2. Install the ZIP with your root manager and reboot. The module tries to install Companion during installation and retries after boot if needed.
3. Tap the module's **Action** button to retry Companion installation or open the app. Action waits up to about 10 seconds. Code 4 with a pending message means work may still finish. Check Companion before trying again. An owner lookup timeout also returns 4, but sends no launch request. Switch to user 0 and retry.

[Download the latest release](https://github.com/SunW1011/tcp-optimizer-pro/releases/latest)

## Updating and removing the module

- Export your configuration before upgrading. Verify the new ZIP, install it through your root manager and reboot. Compare the app and daemon versions with the release. Action can open an older app after a failed upgrade. Keep the error message and retry from user 0. An in-place downgrade is not guaranteed.
- Before removal, pause tuning and export a diagnostic report. Remove the module through the manager, save the restore and cleanup messages and codes, then reboot. Network settings can remain partly restored even if the app was removed. Check Android Settings under user 0 for a remaining app and confirm its identity before removing it. Keep recovery data intact.
- Before changing Private DNS, record the current mode and hostname. Undo requires the original values in the current app session and matching Android settings. After process exit or reboot, use your notes to restore them in Settings.

## Known limits and idle behavior

- After a slow boot lasting more than 5 minutes, startup may be deferred. Some managers never run the late hook. Action reports a deferred start or a previous installation failure. If the daemon stays disconnected, check that the module is enabled and reboot.

- With multiple SIMs or eSIMs, mobile details follow the data connection. The operator shown while roaming may be the visited network. Details may disappear during a switch or when Android gives conflicting information. On 5G NSA, the signal may show LTE RSRP when an NR measurement is unavailable. A 5G label alone does not confirm standalone service.
- The Wi-Fi alert requires at least three losses followed by a return to the same Wi-Fi interface within a 15-minute window. It stays hidden on mobile data. Diagnostics keeps a separate cumulative count.
- Routed VPNs, including split and per-app routes, can pause initial window changes and block Private DNS changes. An idle tunnel alone does not trigger this guard. Dual Wi-Fi can also pause initial window tuning.
- When Android repeatedly overrides TCP Small Queues (TSQ), the daemon backs off for 60 seconds after two automatic repair attempts within 30 seconds.
- **Driver-managed MQ.** On kernels where the Wi-Fi or cellular driver owns the root multiqueue (`mq`) handle, the daemon keeps the root handle in place and narrows live trials to verified leaf qdiscs. Displayed queues may differ from a requested non-`mq` qdisc.
- **Qualcomm IPA.** Control interfaces such as `rmnet_ipa0` are excluded from managed queue inventory.
- With Companion closed and no samples or work pending, the daemon waits for events without polling (0 Hz).

## Diagnostics and bug reports

Open **Tools → Logs** for day-grouped mode changes, guard transitions, and apply results with `All`, `Mode`, `Network`, and `Errors` filters. Open **Diagnostics** for live kernel readback, passive **Network health** counters (Wi-Fi roams, handovers, drops, Signal Guard, VoWiFi Guard), and privacy-filtered report exports. Enable debug logging when reproducing daemon issues.

With root access, compare the queue in Diagnostics with the output of `tc qdisc show` for the active interface.

When filing an issue, include the module version, device model, Android and kernel versions, and an exported diagnostic report. [Report an issue](https://github.com/SunW1011/tcp-optimizer-pro/issues)

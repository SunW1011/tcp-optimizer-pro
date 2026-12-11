[Tiếng Việt](README.vi.md)

# Sun Network Manager (SNM)

Tunes TCP congestion control, packet queues, initial windows, and thermal send limits on rooted ARM64 Android devices (`API 26–37`), and verifies every change directly from the kernel.

## What it does

- **Background daemon:** Lightweight C11 service that stays idle at 0 Hz when nothing changes, snapshots your ROM defaults on boot, and restores them when paused, disabled, or uninstalled.
- **Native Companion app:** Jetpack Compose interface talking over a local Unix socket — no WebView, no internet permission, and no broad storage access.
- **Real kernel readback:** Shows raw kernel names (`bbr3`, `fq`, `fq_codel`, `cake`), distinguishes Driver MQ from Explicit MQ, and includes Ping, Bufferbloat, DoT tests, and JSON backup.
- **Per-Wi-Fi Profiles** match up to 16 SSID or BSSID rules. Choose TCP, Qdisc, initial congestion window (CWND), and Wi-Fi lease settings for each network. The editor warns about incompatible queues.
- **Hotspot and Battery Eco guards** ease tuning while sharing a connection or when an unplugged battery falls below your chosen threshold (5–50%). The cellular guard also accounts for weak signal and packet loss.
- **Auto-Tune wizard** compares compatible TCP and Qdisc pairs, scores the results, and restores the baseline on cancellation. A route change stops the test. Compare up to 50 saved benchmark sessions locally.
- **DNS Latency Race** compares five public resolvers and lets you apply a Private DNS provider in one tap.
- **Quick Settings Tile** opens a picker for Auto, Gaming, Power Save, and Pause/Resume. Open SNM from the picker or long-press the tile. App shortcuts open DNS Race, Auto-Tune, and Diagnostics.

## Reports and backups

| What you save | Filename or location |
| --- | --- |
| Diagnostic report | `snm-diag-YYYYMMDD-HHMM.txt` |
| Debug log exported from the app | `snm-debug-YYYYMMDD-HHMM.log` |
| Configuration exported from the app | `snm-config-YYYYMMDD-HHMM.json` |
| Background daemon log | `/sdcard/Download/snm-debug.log` |
| Legacy CLI configuration backup | `TCP-Optimizer-Pro-config-*.json` |

## Install

1. Verify `TCP-Optimizer-Pro-<tag>-KSU.zip` against `SHA256SUMS` from the same release.
2. Flash the ZIP in KernelSU or Magisk and reboot. The Companion app installs automatically. Use **Action** to open or reinstall it.
3. Keep the same signing key for upgrades, or uninstall the old Companion app first if switching keys.

## Good to know

- Background Auto only samples while the screen is awake and pauses on screen-off or AOD.
- Dual Wi-Fi, active VPNs, weak Wi-Fi signal, battery heat, and ROM TSQ overrides step back only the settings they affect.
- On Driver MQ interfaces, boot priming sets `default_qdisc` for new queues without replacing the driver's root tree.

Found a bug? Open an issue on [GitHub](https://github.com/SunW1011/tcp-optimizer-pro/issues) with your module version, device, Android/kernel version, and exported diagnostics.

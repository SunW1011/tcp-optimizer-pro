[Tiếng Việt](README.vi.md)

# Sun Network Manager (SNM)

Tunes TCP congestion control, packet queues, initial windows, and thermal send limits on rooted ARM64 Android devices (`API 26–37`), and verifies every change directly from the kernel.

## What it does

- **Background daemon:** Lightweight C11 service that stays idle at 0 Hz when nothing changes, snapshots your ROM defaults on boot, and restores them when paused, disabled, or uninstalled.
- **Native Companion app:** Jetpack Compose interface talking over a local Unix socket — no WebView, no internet permission, and no broad storage access.
- **Real kernel readback:** Shows raw kernel names (`bbr3`, `fq`, `fq_codel`, `cake`), distinguishes Driver MQ from Explicit MQ, and includes Ping, Bufferbloat, DoT tests, and JSON backup.

## Install

1. Verify `TCP-Optimizer-Pro-<tag>-KSU.zip` against `SHA256SUMS` from the same release.
2. Flash the ZIP in KernelSU or Magisk and reboot — the Companion app installs automatically (use **Action** to open or reinstall it).
3. Keep the same signing key for upgrades, or uninstall the old Companion app first if switching keys.

## Good to know

- Background Auto only samples while the screen is awake and pauses on screen-off or AOD.
- Dual Wi-Fi, active VPNs, weak Wi-Fi signal, battery heat, and ROM TSQ overrides step back only the settings they affect.
- On Driver MQ interfaces, boot priming sets `default_qdisc` for new queues without replacing the driver's root tree.

Found a bug? Open an issue on [GitHub](https://github.com/SunW1011/tcp-optimizer-pro/issues) with your module version, device, Android/kernel version, and exported diagnostics.

[Tiếng Việt](README.vi.md)

# TCP Optimizer Pro

Kernel-verified TCP congestion control, Qdisc, CWND/RWND and thermal queue management for rooted ARM64 Android devices (`API 26–37`).

## Architecture

- **Daemon (`tcp_daemon`):** Event-driven C11 daemon with 0 Hz idle, per-boot ROM snapshots and automatic restore on pause, disable or uninstall.
- **Companion (`vn.sunw.tcpoptimizer`):** Jetpack Compose UI (no WebView, no `INTERNET` or broad storage permissions) over a local Unix socket and 16 KiB-aligned JNI bridge, authenticated by peer UID, process mapping and pinned APK signing certificate.
- **Kernel Visibility:** Raw lowercase kernel identifiers (`bbr3`, `fq`, `fq_codel`, `cake`) ranked by priority, Driver MQ vs. Explicit MQ detection, 8-layer compatibility report, native Ping/Bufferbloat/DoT probes and SAF JSON backup.

## Install & Upgrade

1. Verify `TCP-Optimizer-Pro-<tag>-KSU.zip` against `SHA256SUMS` from the same release.
2. Flash in KernelSU or a compatible root manager and reboot (installs the signed Companion APK automatically; **Action** opens or reinstalls it).
3. Keep the same signing key for in-place upgrades; uninstall the existing Companion APK if switching keys.

## Runtime Guards

- Background `Auto` samples only while interactive and stops on screen-off or AOD.
- Dual Wi-Fi restores owned Wi-Fi CWND/RWND and releases the Wi-Fi power-save lease; VPN, weak signal, thermal limit and ROM TSQ overrides defer affected knobs independently.
- On Driver MQ, boot priming sets `default_qdisc` for newly created leaves without replacing the driver’s root tree.

Report issues with module version, Android version, device, kernel and exported diagnostics at [GitHub Issues](https://github.com/SunW1011/tcp-optimizer-pro/issues).

[Tiếng Việt](README.vi.md)

# Sun Network Manager

Sun Network Manager tunes TCP on rooted Android devices. The Companion app shows the settings read back from the kernel. Pausing, disabling, or uninstalling the module restores the settings the module changed. If Android or another tool changed a setting in the meantime, the module can leave that value in place and report a conflict.

## What you can do

- Choose Auto, Gaming, Fast download, Video, or Eco. Fast download uses a larger TCP send queue for bulk transfers.
- Set TCP congestion control, packet queues, and initial TCP windows for Wi-Fi and mobile data. Save overrides for individual Wi-Fi networks.
- Ease tuning when the device runs hot, the battery is low, or the signal is weak. Optional background Auto tuning runs while the screen is on.
- Check latency and bufferbloat. DNS Race measures TCP connection time on port 853. It excludes TLS negotiation and DNS queries. Export or restore a configuration backup.

## Requirements

- Use Companion from the Android owner account (user 0). Secondary users and work profiles are unsupported.
- Rooted ARM64 device running Android 8.0 or later.
- KernelSU or Magisk. Available TCP and queue options depend on your kernel.

## Install

1. Download the module ZIP and verify its checksum against `SHA256SUMS` from the same release.
2. Install the ZIP in KernelSU or Magisk, then reboot. The module attempts to install Companion after boot.
3. Use the module's **Action** button to retry installation and open Companion.

[Download the latest release](https://github.com/SunW1011/tcp-optimizer-pro/releases/latest)

## Network limits and idle behavior

- **VPN and Dual Wi-Fi.** An active VPN defers changes to initial TCP windows (CWND/RWND). When two Wi-Fi connections carry routes, the module defers those changes on Wi-Fi. Tuning can resume once the connection settles.
- **Driver-managed MQ.** On some devices the network driver controls the multiqueue (MQ) root. The module leaves it in place. The queues you see may differ from your selection.
- **Settled idle.** With Companion closed, no active sampling and no pending work, the daemon waits for events without periodic polling (0 Hz). Network changes can wake it. Background Auto can sample while the screen is on.

## Logs and diagnostics

Open **Tools → Logs** for recent mode changes, guard activity, and apply results. **Diagnostics** reports the current configuration and kernel settings. Enable debug logging if you need a detailed history of daemon activity.

From a root shell on the device, compare `cat /dev/.tcp_optimizer/status.json` with `tc qdisc show` for the active interface. Qualcomm IPA control interfaces such as `rmnet_ipa0` are outside the managed inventory.

When filing a bug, include your module version, device, Android and kernel versions, and an exported diagnostic report. [Report an issue](https://github.com/SunW1011/tcp-optimizer-pro/issues)

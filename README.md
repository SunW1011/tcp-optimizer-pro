[Tiếng Việt](README.vi.md)

# Sun Network Manager

Sun Network Manager tunes TCP on rooted Android devices and shows which settings the kernel applied. It can adapt to the connection and restore the device's original settings when you pause, disable, or uninstall the module.

## What you can do

- Choose automatic tuning or a mode for gaming, streaming, or saving power.
- Set TCP congestion control, packet queues, and initial TCP windows for Wi-Fi and mobile data. Save overrides for individual Wi-Fi networks.
- Ease tuning when the device runs hot, the battery is low, or the signal is weak.
- Check latency, bufferbloat, and Private DNS response times. Export your settings for backup.

## Requirements

- Rooted ARM64 device running Android 8.0 or later.
- KernelSU or Magisk. Available TCP and queue options depend on your kernel.

## Install

1. Download the module ZIP and verify its checksum against `SHA256SUMS` from the same release.
2. Flash the ZIP in KernelSU or Magisk, then reboot. The Companion app installs automatically.
3. Use the module's **Action** button to open Companion or retry installation.

[Download the latest release](https://github.com/SunW1011/tcp-optimizer-pro/releases/latest)

## Logs and diagnostics

Open **Tools → Logs** for recent mode changes, guard activity, and apply results. **Diagnostics** reports the current configuration and kernel settings. Enable debug logging if you need a detailed history of daemon activity.

When filing a bug, include your module version, device, Android and kernel versions, and an exported diagnostic report. [Report an issue](https://github.com/SunW1011/tcp-optimizer-pro/issues)

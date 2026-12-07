# Changelog

## v3.2.0

### Backend
- Hardened route rollback against late-arriving default route aliases (`EADDRNOTAVAIL` defer until unique) and automatically restored CWND/RWND on unselected routing tables during handover or route loss while preserving live MTU.
- Added boot-primed `default_qdisc` rollback when daemon FD initialization fails, preserved `restore_original` on rejected reapply/resume configs, and isolated Explicit MQ mobile links from overriding the global `default_qdisc`.
- Extended autonomous TSQ/Lowat Guard checks to screen-off route handovers without adding idle wakeups, improved Bufferbloat abandoned-worker detection (`failed`) and HTTP header trailing-whitespace parsing, and read release versions dynamically from `module.prop` in host/companion tests.

### Companion App
- Unified primary, tinted, neutral, and dialog action buttons across all screens with full WCAG 2.1 AA/AAA verification, synchronized `DonationDialog` copy confirmation tinting, and fixed `ThermalStepper` disabled fill.
- Upgraded `GlassToast` with anti-bleed `scrimBacking`, semantic status dot colors, swipe-to-dismiss (0 Hz at rest), and 3-line overflow handling; aligned `GlassDialog` close button for multi-line titles and added `.imePadding()`.
- Mapped IPC/daemon error codes and 28 configuration field errors to localized notices, fixed rapid thermal slider commit races via `ThermalDraftState`, cleared stale `pending` state on config import/recovery, fixed blank/`unknown` SoC fallback, removed `onDraw` allocations in `SlidingSegments` and `BloatGradeHero`, and pruned 283 unused legacy WebUI i18n keys.

## v3.1.0

- Redesigned the Operating Mode selector into an icon-only SVG bar with a persistent single-line active mode badge on the header (including Auto sub-mode resolution).
- Redesigned floating GlassDialog popups with a frosted top-right close button, translucent secondary buttons, and an anti-bleed backing layer to eliminate background text show-through across Light, Dark, and AMOLED themes.
- Added offline SoC commercial name resolution (Snapdragon, Dimensity, Exynos, Tensor, and Kirin) on the Home hardware card while keeping raw hardware identifiers in diagnostic exports.
- Polished Vietnamese localization across operating modes, hardware/network labels, and A/B loss delta formatting.
- Improved Tools A/B comparison to automatically reset the baseline when switching probe type, target, or transport, and clarified the default HTTP load server placeholder (`speed.cloudflare.com`).

## v3.0.0

### Added

- Native Jetpack Compose Companion app over local Unix Domain Socket and 16 KiB-aligned JNI bridge.
- Missing-module section in Kernel Reference for standard TCP/Qdisc options absent from the device kernel, deduplicating `bbr3`/`bbrv3`.

### Changed

- Switched all TCP/Qdisc labels to raw lowercase kernel identifiers (`bbr3`, `fq`, `fq_codel`, `cake`), priority-ranked and without duplicate key sublines.
- Collapsed AGSL glass refraction into one shader pass, removed cross-window dialog blur, defaulted to static Soft Wash, and capped Ambient Orbs to 20 Hz with pause when hidden or covered.
- Scoped Compose state collection away from 2-second telemetry ticks, reused a single Companion IPC thread, and bounded concurrent package queries.
- Moved IPC worker job reaping to `SIGCHLD`, watched `/data/system/packages.list` inode directly, added Kconfig early-stop, skipped unchanged background `status.json` writes, and switched boot APK stamp checks to sub-second precision.
- Shared Guard TSQ conflict backoff across Auto scene transitions and refined `cake` handling on Driver MQ.

### Fixed

- Fixed post-upgrade Companion stalls on FBE devices by waiting on `sys.user.0.ce_available`, watching `IN_ATTRIB` on the IPC directory, and retrying transient Package Manager lookups.
- Fixed an RPC hang when closing the Companion before the IPC thread starts a queued session.
- Fixed false-healthy green and low-contrast badges when battery temperature is `unknown`, and normalized VI/EN sentence casing.
- Fixed Xiaomi AOD detection priority and removed negative PID caching in foreground app detection.

## v2.7.10

### Added

- Added native Home, Apps, Tools and Settings screens with daemon telemetry, optional ambient lighting and language switching.

### Removed

- Removed the embedded web interface and its JavaScript bridge.

### Changed

- Replaced hand-drawn Canvas polyline glyphs with cached 24 dp optical Bezier `ImageVector` icons, equalized Bento row heights, removed nested `ModeBar` borders, and memoized AGSL refraction `RenderEffect` instances.

- Detected Xiaomi `mi_display` Always-On Display via `doze_brightness` when the panel is lit so background Auto stays idle during AOD without getting stuck when the screen turns fully off.
- Clarified Private DNS apply/restore scope, charging thermal thresholds for scenes versus active leases, and Companion app visibility in the English and Vietnamese READMEs.

### Fixed

- Cleared Companion configuration on reconnect and refreshed it when the daemon reports a different revision.
- Kept gateway-only probes selected when the gateway became unavailable and avoided presenting cached Qdisc values as live samples.
- Reported the confirmed operating mode separately from the requested mode and verified revision when reporting Auto network settings.
- Restored late battery sensor discovery during active telemetry, added 60-second backoff recovery for broken battery status descriptors, and cleared `errno` before `fgets()` reads.

- Restored boot-primed kernel state and closed partial descriptors if daemon event-loop initialization fails.
- Re-discovered late-appearing battery temperature sensors during foreground telemetry and reopened broken battery charging-status descriptors after a 60-second backoff.
- Added bounded 15-second recovery retries when Netlink subscriptions or all screen watchers fail while preserving 0 Hz idle during normal operation.
- Preserved route-metric CWND failure status across deduplicated network applies, prevented stale log reads from overwriting newer Logs cache, and avoided labeling overridden `tcp_retries2` values as kernel default.
- Returned `null` instead of an empty list when Companion package scanning fails so cached Apps data is preserved, stopped asserting `mksh` without shell verification in Companion compatibility reports, and cached the timeout mode before subshell execution during Companion reinstalls.

## v2.7.9

### Changed

- Prioritized configuration-driven restore and safe bypass over pending network handover settle windows.
- Condensed advanced Qdisc descriptions when disabled or in Auto mode, moved Settings toasts to the top edge with in-place updates, and styled Support copy feedback as a status badge.
- Refined WebUI transitions, press feedback, and sheet/dialog motion to compositor-friendly transforms and opacity.

### Fixed

- Required a hard kill timeout on portable Package Manager invocations to prevent lingering install locks.
- Allowed Qdisc observation buffers to reach the full declared interface queue limit before returning E2BIG.
- Preserved CWND guard status during optimistic config updates while showing kernel-managed fallback on the Home tile.
- Blurred app search input on filter tap, switched the horizontal filter bar edge to a CSS fade mask, and kept browser polling active after mocked page visibility changes.

## v2.7.8

### Changed

- Restored original network settings immediately when disable or remove markers are created, and kept route changes from applying policy while inactive.
- Bound Qdisc updates to the selected interface index and verified advanced Qdisc options on driver-managed MQ interfaces.
- Kept Dual Wi-Fi guard scoped to journal-owned routes without clearing foreign CWND or RWND metrics.

### Fixed

- Restored pending Wi-Fi power-save leases when the interface returns during normal operation.
- Preserved thermal hysteresis across transient battery read errors, treated valid 0 C readings accurately, and prioritized thermal limits over fixed modes for active leases.
- Hardened daemon and IPC error-descriptor handling, bounded worker shutdown and boot waits, cleared deleted-link journal slots, and honored pending retries while idle.
- Fixed CWND cleanup on restart, manual reapply deduplication, and detached Private DNS updates when an RPC is cancelled.
- Added Companion bridge timeouts and callback limits, handled UDS watch loss, required matching receipts for apply confirmation, stopped offline and pagehide WebUI timers, restored focus outlines on older WebViews, and preserved uninstall state when APK removal fails.

## v2.7.7

### Added

- Added a cached-data warning when an app rescan fails.
- Added focused control outlines for older WebViews and enabled page zoom.

### Changed

- Moved Reset to Auto beside the Wi-Fi profile heading and outlined the active quick-profile icon.
- Animated tab indicators and the thermal bar with transforms.

### Fixed

- Preserved the latest thermal limit across Settings navigation and delayed saves.
- Preserved cold battery readings in tenths of a degree and retried interrupted Bufferbloat downloads without grading them.
- Blocked Companion installation and launch for disabled modules and modules pending removal. Reported incomplete APK removal separately from network restoration.
- Updated OTA metadata after the release ZIP is publicly downloadable and prevented an older version code from replacing a newer one.
- Read the daemon version from its command-line output when the status snapshot is unavailable.

## v2.7.6

### Added

- Added sliding indicators for the Settings, network test, log, kernel reference, and donation tabs.
- Added tap-to-copy for donation details and a brief confirmation on the copy button.

### Changed

- Matched app modes and quick profiles to the Home palette and gave each thermal preset its own selected color.
- Grouped Settings rows under plain headings and gave backup feedback its own surface.

### Fixed

- Fixed temperature jumps and stale notices during rapid edits and delayed readback.
- Kept notices visible inside modal dialogs, wrapped diagnostic text, and spaced long Sysctl values.
- Removed the floating accent above the operating modes and kept bottom sheets opaque in motion.
- Prevented the log layout from flashing during navigation and kept quick-profile rows steady during settings changes.
- Labeled the built-in mode on app rows so filtered results explain why they appear.

## v2.7.5

### Added

- Added distinct colors for all five operating modes, a sliding selection indicator, and a short icon animation.

### Changed

- Highlighted the active network profile and moved hardware details above the route summary.

### Fixed

- Fixed the gray status background on the top bar and hid WebView scrollbars while retaining scrolling.

## v2.7.4

### Changed

- Documented the WebView requirements and the two backup and diagnostic save flows.
- Improved disabled-control contrast and text wrapping on narrow screens.

### Fixed

- Applied the Auto deep-sleep limits on screen-off and AOD transitions before idle.
- Blocked config writes after disable or removal, kept Private DNS changes and rollback running after a Companion disconnect, and verified uninstall when the APK was already absent.
- Recovered display monitoring and battery status readers on existing wakeups, and retried identical log messages after a failed write.
- Recognized additional cellular interfaces, improved older WebView rendering, and retried failed tab loads.

### Removed

- Removed an unused network profile translation key.

## v2.7.3

### Changed
- Improved contrast, touch targets and keyboard navigation across the three WebUI themes.
- Reduced repeated telemetry updates and deferred offscreen rendering for long app and log lists.
- Kept log and app lists readable in landscape and split screen.

### Fixed
- Restored the last WebUI theme when Companion opens and aligned the WebView with the keyboard.
- Added layout fallbacks for older WebViews and kept dialogs within the safe area.
- Refreshed the guard test timestamps before checking the live state.

### Removed
- Six unused English and Vietnamese translation keys.

## v2.7.2

### Changed
- Companion Back returns to Home after dismissing any open overlay. The keyboard leaves room for text fields.
- Settings switches and secondary controls have larger touch targets. Sheets and buttons respect reduced-motion preferences.
- Compatibility reports read the saved Qdisc choices and accept Wi-Fi drivers without power-save readback.

### Fixed
- Background Auto releases thermal limits after sustained cooling at both slower sampling intervals and keeps recent readings visible in the WebUI.
- Foreground app detection checks multiline freezer state and skips more OEM launchers.
- Optional TCP retry tuning can move up or down within the recorded ROM limit. Restore returns the original value.
- Expiring IPv6 router advertisements stay untouched when an IPv4 route update fails temporarily.
- Restore is blocked while an apply is pending, and Bufferbloat rejects invalid HTTP response framing.

### Removed
- Unused translations and WebUI exports. The Eco filter shows only apps assigned to Eco.

## v2.7.1

### Changed
- Made checked switch thumbs actually visible on Dark/AMOLED and added focus outlines to every switch and App search.
- Bumped tight controls to 40 px, padded Quick Profiles so corners stop getting clipped, and separated thermal buttons from their background.
- Unified Kernel Reference and Support tabs; toned down the second primary button in DoT.
- Reused interface counter FDs and stopped rescanning thermal zones for GPU/Wi-Fi sensors your phone doesn't have.
- Action now prints the real Companion install error code instead of silently shrugging.

### Fixed
- Stopped Bufferbloat from rage-quitting slow downloads right after HTTP headers.
- Taught the 60s Companion watchdog to reset its timer while live pushes are flowing.
- Bumped log dedup to 1,024 bytes and rolled back half-written debug lines instead of gluing timestamps together.
- Restored Quick Profile takeover over custom Auto settings, plus a direct fallback when `timeout` is missing.

### Removed
- Evicted 4 unused nav SVGs and 9 dead localization strings.

## v2.7.0

### Added
- Compact temperature bars on Home, a Bufferbloat A+ to D scale, a cancel button, and a second HTTP load provider.

### Changed
- Folded route details into the connection card and grouped Ping, Bufferbloat, and DoT into one tabbed panel.
- Better keyboard access for app profiles, settings info buttons, and the USDT address (no more lone character falling onto line two).
- Batched debug writes, cut redundant kernel readbacks, and split route observation and Companion peer discovery out on their own.

## v2.6.2

### Changed
- Background Auto now backs off from 2s to 5s to 15s when idle instead of poking the CPU every 2 seconds all day.
- Moved config and installer locks off flash onto runtime tmpfs, with retries for brief startup lock contention.
- Fixed theme contrast, widened touch targets, and cleaned up the shared Wi-Fi/mobile recommendation control.

### Fixed
- Kept fresh interface flags and MTU on merge; restored Android API and conflict details in diagnostic exports.
- Fixed recommended-profile takeover when CWND was already on, and stopped pointless thermal rescans without a skin sensor.

## v2.6.1

### Added
- Boot-time Qdisc priming for compatible MQ leaves, naming the chosen Qdisc in reboot notices.

### Changed
- Clarified quantum, CAKE Diffserv, and low-latency descriptions.

## v2.6.0

### Added
- Live event-driven status pushes in Companion and mid-test Bufferbloat latency/throughput readouts.

### Fixed
- Wi-Fi diagnostics after roaming and repeated Qdisc refreshes while waiting for VPN to disconnect.

## v2.5.6

### Changed
- Routed public probes over active VPNs and blocked strict Private DNS changes while tunneled.
- Kept pending applies across handovers and surfaced TCP ownership conflicts after kernel readback.
- Synced Companion theme/system bars, added launcher-visible system apps, and polished WebUI accessibility.

### Fixed
- Transient Wi-Fi power-save failures, escaped Unicode, and exclusive shared-storage saves.

## v2.5.5

### Fixed
- Persistent TCP/Qdisc conflicts after external edits — changing a network setting or hitting Reapply reclaims ownership while preserving the original value for Restore.

## v2.5.4

### Changed
- Clarified why hardware MQ limits choices to Auto and fq.
- Hid half-loaded Home cards at startup and gave Companion a short wake window for a fresh snapshot.

### Fixed
- Companion System theme on launch and live Android light/dark switches.
- Battery badge during cooldown; kept the TSQ cap until the battery actually cools.

### Removed
- Internal IPA control interfaces from the secondary network list.

## v2.5.3

### Added
- Matched cellular CLAT support for IPv4 probes and longer Bufferbloat/Private DNS timeouts.

### Changed
- Broader backlight, thermal, and radio checks; more system apps and extra HyperOS overlay filters.
- Clarified advanced Qdisc behavior in Auto and showed driver MQ as informational.

### Fixed
- Initial TCP windows after Wi-Fi roaming/band steering while keeping expiring IPv6 RAs intact.
- Repeated event logging after log clears and safe interface names in diagnostic exports.

## v2.5.2

### Changed
- Filtered repeated secondary Wi-Fi events, read channel frequency before applying windows, and filtered 3 more HyperOS overlays.
- Bounded Companion worker shutdown, aligned import limits, and capped Wi-Fi radio probes at 2s.
- Better narrow-screen contrast/truncation and Wi-Fi Direct names in diagnostics.

### Fixed
- Dual Wi-Fi restore now ignores self-echo Netlink events and keeps live gateway/MTU.
- Cleared stale Signal Guard status when sampling stops and kept thermal recovery alive across screen changes.

## v2.5.1

### Added
- Worker restart backoff and a bounded app icon cache.

### Changed
- Served fast reads inside the IPC worker, cut redundant telemetry updates, and synced public metadata before draft releases.

### Fixed
- Companion config picker, full imports, Android Back navigation, and upgrades via Action.

### Removed
- Periodic Companion polling while idle.

## v2.5.0

### Added
- App-owned Unix socket for Companion with daemon-side peer authentication.

### Changed
- Bundled Companion APK in the module ZIP and launched it from Action.

### Fixed
- Back navigation and saving to document providers that omit display names.

## v2.4.0

### Added
- Standalone Companion app running the same WebUI, Android document picker for exports/reports, and real app labels/icons.

### Changed
- Release packaging now ships the module ZIP and signed APK with one shared checksum file.

## v2.3.2

### Added
- HTTP load throughput readout in Bufferbloat results.

### Changed
- Icon-only Home mode buttons with accessible labels, single-row 320 px temps, side-by-side A/B results, and collapsible route details.
- Opaque top/bottom bars, unified segmented controls, consistent radii/fonts, and a 4-column 0.5°C thermal picker.
- Regrouped System cards with side-by-side Reapply/Restore, single-line app metadata, log actions in the header, and sharper AMOLED delete contrast.

## v2.3.1

### Added
- Read-only battery thermal bar, 0.5°C steps, 3 presets, exact picker, and a Companion-ready save adapter.

### Changed
- Moved profiles/routes into the Home header, TCP metrics into a 2×2 grid, and temps into one strip.
- Ranked TCP/Qdisc pickers, disabled incompatible MQ queues, added real app labels with bounded icon loading, and synced probes with active language.

## v2.3.0

### Added
- VPN protection for initial TCP windows (restores physical IPv4/IPv6 routes and resumes 5s after disconnect) plus VPN pause status in UI/reports.

### Changed
- Kept compact TSQ readouts on one line on narrow screens.

### Fixed
- Missing app icons on first visit when opening from cache.

## v2.2.6

### Added
- Installed app icons (with initial fallback) plus GitHub, Telegram, and offline bank/USDT QR codes.

### Changed
- Split daemon vs routing controls, aligned System buttons, full-width Bufferbloat button, and added a startup-only log note.

## v2.2.5

### Added
- Shared folder browser for backups and diagnostic exports, including creating folders.

### Changed
- Pinned Network/Advanced/System tabs, streamlined Export/Import flow, and simplified diagnostic preview actions.

## v2.2.4

### Added
- Clear button for suggested backup/report filenames.

### Changed
- Unified folder picker, shorter default filenames, Android file picker on main Import, and Save file first in diagnostics.

## v2.2.3

### Added
- Custom filenames/folders with overwrite confirmation, Android file picker JSON import, and Dual Wi-Fi deferral details.

### Changed
- Rechecked pending applies after backgrounding and clarified paused app-rule notices.

### Fixed
- CWND status on restore/pause, plus keyboard dismissal and focus restoration on app sheets.

## v2.2.2

### Added
- Dual Wi-Fi pause notice in Home and Settings.

### Changed
- Restored Wi-Fi CWND on Dual Wi-Fi (15s resume on single Wi-Fi), released Gaming Wi-Fi lease, and deferred station queries 2.5s after link events.

## v2.2.1

### Changed
- Single-row mobile radio readouts, preferred Kernel Reference ordering, clearer Lowat/CWND text, and shorter app hints.

### Fixed
- Kept Light theme when host WebView prefers dark; enabled TCP low-latency leases under Auto with guards intact.
- Kept Signal Guard sampling via kernel retransmits, included restore/resume/reapply in Apply filter, wrapped RTT ranges, debounced thermal saves, and cleared Quick Profile highlights when paused.

## v2.2.0

### Added
- Quick Profiles (*Maximum speed*, *Gaming / Low latency*, *Balanced & battery saving*) and live autocork/SACK/retry/ECN sysctls.

### Changed
- Auto TCP order `BBRv3 → BBRv2 → BBR → CUBIC → Westwood → H-TCP → Reno`; grouped/collapsed settings, rewritten Kernel Reference, dedicated Private DNS card, colored Bufferbloat, and compact logs.

### Fixed
- IPv6 zone IDs in local DNS, fixed manual app TSQ/Lowat limits, kernel retry labels, neutral disabled CAKE options, scoped MQ reboot notice, and informational TSQ backoff.

## v2.1.2

### Fixed
- Driver MQ reboot-wait notice, 15s mobile radio refresh, loss-capped Bufferbloat grades, same-network A/B deltas, and skipping DoT on local DNS.
- Omitted unknown Wi-Fi generations, synced handover titles, kept all 6 bloat cells on repeats, and set a 44 px touch target on TCP retries.

## v2.1.1

### Changed
- Moved all select menus to the shared bottom sheet with matched EN/VI descriptions and theme contrast.

### Fixed
- Restored page scroll after closing pickers.

## v2.1.0

### Added
- Eight-layer compatibility report, privacy-filtered diagnostic export, Unisoc/Exynos interfaces, extra thermal sensors, and OLED panel states.

### Changed
- Runtime TCP/sysctl detection (`fq_codel` fallback), excluded CLAT/VPN from physical tuning, stripped local mobile gateways, and required full TLS/CA verification before switching Private DNS.

## v2.0.2

### Fixed
- Associated AP from BSS cache, valid RSSI preservation, concurrent apply/resume deadlines, and paused/Qdisc/recommended labels.

## v2.0.1

### Fixed
- AP BSSID from station replies, rounded Bufferbloat delta, single battery thermal dot, and reused standby mobile readback.

## v2.0.0

### Added
- Thermal, TSQ, link, and lease readback, Bufferbloat grade in grid, and a separate boot Qdisc switch.

### Changed
- Left Wi-Fi power saving with Android (opt-in F16 Gaming lease), isolated secondary Wi-Fi, `10/20` on 2.4 GHz, 5s Gaming overlay hold, Signal Guard 4s recovery, and median of 5 idle ICMP probes.

## v1.9.4

### Fixed
- Mobile radio field splitting on `mksh`, eSIM slot indices, ICMP warmup, 64 MiB/4.8s/7.5s Cloudflare streaming, preserved idle ping tiles, and missing units.

## v1.9.3

### Added
- On-demand Bufferbloat test, Home A/B latency comparison, and active SIM LTE/5G/RSRP refresh.

## v1.9.2

### Added
- Timestamped JSON backup export/import, bounded `TCP/853` DoT ClientHello probe, legacy bridge support, disable/remove markers, and journal retention on failed uninstall.

## v1.9.1

### Fixed
- Gateway-only ping metrics, `Inactive` standby link labels, confirmed Driver MQ on Home, and device RAM in details.

### Removed
- Stray Python cache files from the archive.

## v1.9.0

### Added
- Tappable Wi-Fi diagnostics, selectable/custom egress-bound ping targets, and read-only Private DNS + DoT check.

### Changed
- Collapsible route diagnostics, Bento kernel verification card, and synced daemon/WebUI versions.

### Fixed
- Label wrapping in Settings and Apps.

## v1.8.1

### Changed
- Explained Auto TCP/Qdisc picks in details and moved CAKE Diffserv to segmented buttons.

### Fixed
- Displayed the running daemon version in the header.

## v1.8.0

### Added
- Optional Gaming Wi-Fi and TCP leases, independent IPv4/IPv6 `initcwnd`/`initrwnd`, PIE/FQ-PIE, MTU quantum, CAKE Diffserv, expanded Wi-Fi diagnostics, and KSU Next OTA + release workflow.

### Changed
- Leases, route windows, and advanced Qdisc options default off on fresh installs.

## v1.7.0

### Added
- Cellular/VPN detection, handover debounce, first/min–max RTT metrics, and a copy-logs button.

### Changed
- Replaced hardcoded device profiles with runtime TCP/Qdisc capability detection.

## v1.6.1

### Changed
- Shipped the C11 Netlink daemon with 16 KiB ARM64 ELF alignment and refined EN/VI WebUI.

### Fixed
- TSO `errno=16` handling and WebView diagnostic export.
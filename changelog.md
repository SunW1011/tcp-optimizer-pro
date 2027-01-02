# Changelog

## v4.13.4

### Changed
- Refined translucent chips and status banners to maintain strong text and icon contrast while preserving frosted glass clarity across light, dark, and pure black themes.
- Improved adaptive setting rows, backdrop subtitles, and history selection prompts so longer Vietnamese labels stay readable without clipping on narrow screens at larger font sizes.
- Scoped automated checks further for skill and unit test updates and reused the verified companion package to avoid duplicate build uploads.
- Aligned project documentation and skill guidance with current cellular detection, tunnel classification, and instability window behavior.

### Fixed
- Hardened dual-SIM and embedded SIM cellular detection across up to 32 records to stop cross-slot signal leaks, clean up roaming operator names, reject malformed readings, and preserve older radio labels.
- Fixed tunnel detection so explicit VPN links are never misclassified as carrier translation interfaces, prevented malformed byte counters from reporting as valid, and added a safe copy fallback for recovering damaged configuration files when hard links are blocked.
- Kept cellular carrier, radio type, and signal strength synchronized so standby Wi-Fi and VPN states never mix missing labels with live signal readings, and added live language and theme updates for the Quick Settings tile.
- Prevented open dialogs and sheets from losing state during configuration or language changes, moved backup review translation off the main thread, and kept mixed screen-off and always-on pulse logs accurately labeled without duplicate counts.
- Simplified Quick Settings picker text during status checks, synchronized top-bar cancellation for loaded latency tests, and tightened lock checker option validation and Vietnamese unit spacing.

## v4.13.3

### Changed
- Replaced the cumulative Wi-Fi drop alert on Home with a dismissible 15-minute Wi-Fi instability window that hides automatically on cellular networks and resets on new flaps or restarts.
- Kept the kernel sysctl reference sheet calm while connected and fresh, showing a relative age only when data is stale or disconnected.
- Scoped automated build workflows to skip redundant runs and unrelated native jobs on UI-only changes while keeping full verification for releases.

### Fixed
- Aligned manual refresh and live diagnostics for driver-managed multi-queue schedulers so status badges no longer flicker between matching and unmatched states.
- Prevented traffic byte totals from resetting to zero or jumping backward between automatic sampling intervals and cleared rolling history on network changes.
- Improved dual-SIM cellular detection to ignore conflicting subscription states during data switches and fall back to LTE signal strength on LTE-anchored 5G connections.
- Allowed tapping an active custom IP TTL pill to reopen the editor, cleared outdated DNS over TLS notices after switching providers, locked the open mode sheet when offline or busy, and surfaced unconfirmed save notices across app rules and quick profiles.

## v4.13.2

### Fixed
- Kept mobile signal readings within the active 5G NR, 4G LTE, or fallback sensor range and labeled the active signal source clearly on the Home screen.
- Separated packet-loss signal guard alerts from weak-signal triggers so active guards never display an unrelated foreground signal reading.
- Improved Private DNS switching and DNS Speed Test auto-apply so external Settings changes are preserved, redundant switches keep any valid prior Undo target, and partial receipt states never offer a stale Undo action.
- Fixed automatic DNS discovery when Android reports an empty validated DNS list alongside active DNS servers.
- Protected config backup import and Undo snapshots from overwriting or losing rollback state if saving fails, and disabled Merge when all incoming entries are skipped by limits.
- Prevented Live Telemetry from mixing live retransmit values into historical scrubbed samples, showing stale rates when traffic data is unavailable, or drifting while scrubbing new samples.
- Enforced a consistent 600 ms hold duration on Clear Logs regardless of system animation scale, refreshed day labels across midnight or timezone changes, and stopped background aurora animations while dialogs cover the screen.
- Fixed mid-scan app list refreshes, manual route snapshots overriding stale-route warnings, and automatic radio refresh throttling across route changes on the same transport.

### Changed
- Improved Clear Logs hold-button contrast across Light, Dark, and AMOLED themes with a dedicated bottom progress indicator.
- Added screen reader custom actions and localized sample-offset labels for inspecting Live Telemetry history, plus accessibility-aware notice timeouts in copy dialogs.
- Updated DoT probe failure messages to report the observed connection failure without assuming ISP non-support, and aligned the Home two-column breakpoint with the navigation rail threshold.

## v4.13.1

### Fixed
- Restored live cellular carrier, radio technology (5G, 5G NSA, and 4G LTE), and RSRP signal reporting on dual-SIM mobile data connections while keeping screen-off idle power unchanged.
- Fixed stale route recovery during mobile data interface handovers so the background engine clears stale states promptly and continues folding passive always-on display transitions cleanly.
- Removed the duplicate disconnected label on the Home Wi-Fi tile while keeping tile height and alignment balanced with the Mobile tile.

### Changed
- Updated the Auto mode status badge to distinguish medium-traffic boosts from video-app streaming so non-video traffic is labeled accurately.
- Slightly strengthened the floating bottom navigation bar backdrop scrim in Glass style to improve legibility over scrolling cards.

## v4.13.0

### Added
- Added depth-aware stacked sheet occlusion so nested modal sheets stay legible while covered parent sheets recede and pause behind-window blur.
- Added localized TalkBack expanded and collapsed announcements across all expandable disclosure cards in the companion app.
- Added automated UI behavior coverage for stacked sheets, disclosure controls, and confirmation actions alongside full unit and release lint checks.

### Changed
- Hardened daemon command receipts, configuration locking, durability verification, and bounded worker timeouts for reliable state transitions under contention.
- Hardened Private DNS commit, undo, and recovery handling with bounded transaction deadlines and rollback verification.
- Tightened route, VPN, Wi-Fi station, journal, installer, and battery charging validation so diagnostics report exact observation validity.
- Tuned tab and section transitions for crisp, ghost-free handovers and switched the throughput sparkline to drag-only scrubbing with truthful haptics.
- Enforced WCAG AA contrast on action chips and tinted buttons across all theme and surface style combinations, and pre-parsed probe and configuration payloads to reduce UI work.

### Fixed
- Eliminated bottom-sheet disclosure stutter and clipping by removing outer spring conflicts and smoothly scrolling expanded panels into view.
- Fixed adaptive action-bar stacking for log-clearing confirmation and paired buttons across narrow screens, long labels, and larger font scales.
- Eliminated unnecessary app-cache failure noise on cold paths and synced companion diagnostics, thermal, and Private DNS views with all updated backend signals.

## v4.12.1

### Changed
- Replaced fixed screen-width breakpoints across Home, Apps, Tools, Diagnostics, and Settings with real content-width measurement so badges, metadata, action pairs, comparison tables, and metric grids stay inline whenever they fit across all device sizes, languages, and font scales.
- Upgraded tab and section transitions across the companion app to an overlapping cross-dissolve for smoother navigation while keeping instant switching under reduced motion.

### Fixed
- Eliminated the brief blank backdrop flash when switching between bottom tabs and section segments across AMOLED, Dark, and Light themes.
- Deduplicated dialog and sheet window blur updates and prevented a one-frame position jump when catching a settling bottom sheet.
- Reduced unnecessary 2-second UI recompositions on Home, Apps, and Measure screens, eliminated header title shifts while probes are running, and improved sparkline scrub and reduced-motion disclosure smoothness.

## v4.12.0

### Changed
- Raised the resting interactive Wi-Fi 6, 6E, and 7 transmit queue floor in Auto mode when no guards are active so short high-speed bursts aggregate smoothly while keeping Gaming, Power Save, cellular, and sleep limits unchanged.
- Unified live status freshness tracking across Home, Diagnostics, and the Quick Settings tile using suspend-aware monotonic timing and a single boundary timer instead of repeating background timers.
- Improved narrow-screen layout spacing on compact phones so app mode badges, benchmark history actions, comparison tables, bufferbloat metrics, and the Home connection header stay readable without crowding, and adjusted wide navigation rail spacing.
- Shortened delayed-update status copy for single-line top bar fit and added subtle toggle haptics on switches.

### Fixed
- Fixed Auto-Tune reporting an error after successfully saving a first per-network Wi-Fi profile or saving a Wi-Fi default while a specific network rule remains active.
- Fixed the Quick Settings tile Open app action on newer Android versions by opting into background activity launch for the pending intent.
- Fixed Diagnostics screens, Home, and Quick Settings tiles falling out of sync when live updates stall, and fixed Diagnostics exports dropping stale states or longer multi-queue parent identifiers.
- Fixed Settings writes occasionally reordering when leaving and re-entering Settings while an earlier change is still saving.
- Fixed automatic DNS discovery timing out prematurely under load by aligning nested discovery deadlines across the daemon and Companion app.
- Fixed debug log directory traversal failing through execute-only parent folders and strengthened local socket peer verification on modern Linux kernels with automatic fallback.
- Fixed reduced-motion handling in scrollable segment bars and export dialogs, prevented unintended chart haptics during vertical scrolling, enabled live cross-window blur fallback in dialogs, reused parsed log entries across midnight transitions, and aligned profile sheet notices with accessibility reading timeouts.

## v4.11.0

### Changed
- Made the Glass Backdrop stay completely static at zero idle refresh rate when untouched while preserving smooth scroll parallax motion, and updated backdrop descriptions accordingly.
- Switched live status freshness tracking in the Companion app to monotonic stream arrival timing with hysteresis so healthy status updates stay steady on screen.
- Phase-locked daemon status sampling to a steady cadence and removed extra post-rename delays for faster, more predictable status delivery.

### Fixed
- Fixed a brief single-frame flash where confirmed status text momentarily reverted to a stale warning during normal live updates.
- Fixed concurrent setting writes occasionally reordering when changed rapidly in succession.
- Fixed stale network details remaining visible after the Companion app disconnects from the daemon.
- Fixed overlapping navigation or DNS changes while an Auto-Tune winner is still being applied.
- Fixed bounded Wi-Fi radio queries, one-shot subscription retry backoff, channel-steering band and PHY label updates, and stale cellular channel refreshes before window tuning.
- Fixed queue discipline comparison, original low-latency value validation, non-blocking daemon lock handling, and installer timeout fallback behavior.

## v4.10.0

### Changed
- Removed interior card divider lines and live throughput chart horizontal gridlines across the Companion app, replacing crisscrossing metric grids with clean rounded inset tiles and consistent spacing while preserving outer glass borders.
- Upgraded preset import sheets with continuous in-place morphing, grouped Wi-Fi profile queue selectors with incompatibility explanations, subtle directional tab transitions, pointer-driven live throughput sparkline scrubbing, and hold-to-confirm protection before clearing logs.
- Updated preset import and undo previews to display localized setting names and formatted values such as temperatures, percentages, and toggles.

### Fixed
- Distinguished clean VoWiFi and protected queue tree holds from apply failures, cleared pending apply indicators and Quick Settings tile locks immediately once changes are acknowledged, and surfaced unconfirmed Wi-Fi low-latency lease releases.
- Added full diagnostics, log timeline, and dictionary support for protected queue trees, multi-queue CAKE leaves, and new backend stage labels, and aligned Tools tab navigation locks with active network probes alongside inline Cancel actions.

## v4.9.0

### Changed
- Kept the Sun Network Manager title consistent in the top bar across the Home, Apps, and Tools tabs.
- Refined Qdisc picker labels to distinguish driver-managed multi-queue links, policy limits, and queues requiring manual parameters or test emulation.
- Added read-only detection for multi-queue CAKE trees without modifying kernel-managed roots.

### Fixed
- Prevented manual Wi-Fi toggles from counting as unexpected Wi-Fi drops and cleared the Home drop warning automatically once Wi-Fi recovers or is turned off.
- Enforced the multi-queue leaf Qdisc policy on live updates and blocked unparameterized or test-only Qdiscs from trials and live applies while keeping legacy imports readable.
- Refreshed stale VoWiFi guard state before pending changes without polling, and applied Wi-Fi channel-switch band updates without waiting for a roam.
- Hardened standalone apply VoWiFi protection and journal validation for Qdisc options and low-latency leases.

## v4.8.1

### Fixed
- Synchronized the in-app top bar brand icon with the new Glass Stack launcher artwork.

## v4.8.0

### Changed
- Redesigned the companion app icon and module banner with a cleaner layered glass aesthetic.
- Reduced redundant storage writes by skipping unchanged configuration and scene updates while preserving durability barriers.
- Sized large IPC responses accurately to avoid excess memory retention under heavy log reads.

### Fixed
- Prevented display brightness ramps from triggering unnecessary background Auto samples while the screen stays interactive, and ensured idle wake timers disarm cleanly.
- Fixed Max Speed recovery after thermal or battery throttling where a system macro could mask the priority check.
- Separated isolated wireless quality notifications from real link topology changes to avoid redundant handover resets, and resumed deferred profiles once VoWiFi protection ends.
- Hardened multi-queue qdisc readback, cellular priming deferral, TTL restore validation, non-blocking test cancellation, and bounded log rotation under storage errors.
- Improved POSIX shell portability and exclusive lock handling across KernelSU Next, Magisk, and minimal BusyBox environments.

## v4.7.1

### Changed
- Show a Live telemetry status while active updates are within 2 seconds instead of displaying a static 0-second age counter.
- Replaced accent picker palette icons with solid circular color swatches for clearer visual selection across Light, Dark, and AMOLED themes.

### Fixed
- Kept the Logs header action bar and filter row cleanly inline on 384dp-class screens instead of stacking into four rows.
- Aligned metric numbers onto a single horizontal baseline in the Network Health card when adjacent labels wrap to two lines.
- Allowed collapsed activity log summaries to wrap up to two lines so repeated mode transitions do not clip, and prevented abbreviated package names from flashing in the recent apps strip on cold open.

## v4.7.0

### Added
- Six WCAG-verified accent color options (Sapphire, Iris, Teal, Emerald, Amber, Rose) in Appearance settings.
- Prompt when enabling the debug log over an existing file, letting you choose Overwrite, Append, or Cancel with live file size reporting.

### Changed
- Elevated Liquid Glass backdrops with deeper multi-layer lighting, specular crests, and active accent integration while keeping static backdrops at 0 Hz idle.
- Simplified the Theme picker sheet by removing redundant per-option subtitles and refined responsive layouts, scroll preservation, and banner conciseness across screens.

### Fixed
- Eliminated self-triggered configuration reloads during active trials and hardened debug log rotation, disable draining, and crash recovery.
- Improved Private DNS rollback consistency, uninstall lifecycle locking, companion fallback verification, and early boot lock release.
- Hardened screen-state recovery, sleep transitions, thermal/battery manual-mode recovery, and Signal Guard idle behavior during Dual-Wi-Fi or tethering.

## v4.6.0

### Changed
- Unified the Measure lab tools (Ping, Bufferbloat, Private DNS, DNS speed, and Auto-Tune) with consistent card padding, status badges, structured idle views, and balanced action layouts across phone widths and large font scales.
- Upgraded TCP, Qdisc, Mode, and Settings picker sheets into grouped inset cards with clear section headers, higher-contrast selection indicators, and non-truncating scheduler chips.
- Consolidated Network Health metrics into a single balanced card with an integrated recent-activity footer and responsive vertical fallback.
- Parallelized static analysis and virtual-machine test jobs, added concurrency queuing and dependency caching to the build pipeline, and tightened lock and clock error handling in module hooks.

### Fixed
- Fixed Private DNS card header padding, duplicated Automatic status labels, asymmetric DNS speed button wrapping, and fragmented Auto-Tune candidate layouts.
- Fixed Companion peer lookup to reject incomplete package-list reads and retry transient directory scan errors.
- Eliminated deferred boot retry timing races and fixed changelog validation tests for releases without an Added section.

## v4.5.5

### Added
- Added automatic package-change cache invalidation and in-memory app list and icon caching for instant Apps tab loading.
- Added progressive transmit-queue backoff up to 5 minutes with per-streak log deduplication and explicit kernel readback drift reporting.

### Changed
- Redesigned the Socket Buffer details sheet into a compact Receive and Send summary with on-demand memory and kernel autotuning notes.
- Shortened Quick Settings tile tap labels and options to fit cleanly on a single line across phone screen widths.
- Removed the leading `v` prefix from the Settings header version badge.
- Refined English and Vietnamese interface and glossary wording for technical accuracy and natural phrasing.

### Fixed
- Eliminated Apps tab reload delays, blank surface flicker on resume, and premature unavailable labels while scanning.
- Fixed passive screen-off verification so readback drift accurately updates error counts and distinguishes unreadable readings from real drift.
- Expanded skin thermal sensor detection to recognize standard millidegree Qualcomm and AOSP skin thermal zones while continuing to reject ambiguous aliases.

## v4.5.4

### Added
- Added explicit validity and provenance indicators for gateway, counters, cellular signal, battery supply, and proxy thermal sensors.
- Added preflight checks for ARM64, Android 8+, and free storage before module installation.
- Added inline feedback banners inside the Wi-Fi profile sheet and localized Quick Profile diff summaries.

### Changed
- Tightened kernel and telemetry reporting so missing, stale, or ambiguous readings stay blank instead of falling back to defaults or guessed units.
- Unified VPN and 464XLAT route checks across tuning, probes, and trials, including split-default and per-app policy routes.
- Limited blocking boot queue priming to one second and kept Action taps serialized within a single ten-second deadline.
- Removed redundant in-window blur passes, enforced zero-motion Reduce Motion idling, and raised Light theme warm-text contrast to WCAG AA.

### Fixed
- Preserved recovery ownership across corrupt, unreadable, or interrupted journal and Private DNS undo states.
- Synchronized Companion IPC write buffers across rapid restarts and prevented overlapping Quick Settings tile or config mutations.
- Prevented unconfirmed removal from clearing recovery state and isolated installer traps from root managers.
- Fixed Auto-Tune trial cleanup on early cancellation, timeline row touch targets, duplicate queue badges, and floating toast overlap over history controls.

## v4.5.3

### Added
- Added a Mode picker to the Quick Settings tile and network health counters to diagnostic exports.
- Added a registration indicator for Wi-Fi calling during network changes.

### Changed
- Limited the Action button wait to ten seconds. Code 4 means work may still be running.
- Kept the last successful DNS result separately for Wi-Fi and mobile data.
- Checked battery temperature and power saving every second while Gaming uses low-latency Wi-Fi.

### Fixed
- Prevented a paused mode from staying paused after a mode change from Quick Settings.
- Protected the previous backup when an import fails and rejected duplicate Wi-Fi rules.
- Preserved spaces in Wi-Fi names and stopped counting the same roam twice.
- Prevented overlapping DNS changes and stopped tuning trials when the network changed.
- Improved recovery after interrupted Private DNS changes and module removal during startup.

## v4.5.2

### Added
- Auto-Tune goal presets (`Balanced`, `Gaming`, `Throughput`).
- Automatic `Before -> After` result cards and 1-tap summary copy in Network Lab.
- 1-tap `Recent apps` rule assignment and per-SSID save from Auto-Tune.
- Inline Wi-Fi profile editing and queue topology badge in Wi-Fi Details.
- Smart Private DNS (`Test & apply fastest`) with per-transport history.
- Diagnostics `Network health` card and Home health banner.
- Selective backup export/merge-import with optional SSID anonymization and undo.
- Quick filters (`All`, `Mode`, `Network`, `Errors`) in Activity Log.

### Changed
- Coalesce locked-idle AOD pulses in debug logs while keeping `0 Hz` idle.
- Add `Cycle modes` option and atomic resume to the Quick Settings tile.
- Rewrite English and Vietnamese UI copy to remove legacy labels and stiff phrasing.

### Fixed
- Clear stale foreground app state on sleep entry.
- Verify unchanged mode on hostname-only Private DNS undo instead of rolling back.

## v4.5.1

### Changed
- Resolve driver-managed `mq` interfaces with uniform `fq` leaves cleanly and clear false queue warnings.
- Limit Auto-Tune qdisc trials to the verified leaf on driver-managed `mq` interfaces.
- Reduce foreground and display churn during transient overlays and brief screen wakes.
- Scope conflict backoff strictly to real external sysctl overrides.

### Fixed
- Harden daemon timers, atomic file writes, Private DNS undo receipts, and VoWiFi roam handling.
- Bound Wi-Fi low-latency release retries and background helper cleanup.

## v4.5.0

### Added
- Day-grouped Activity Log with collapsed repeat runs (`xN`) and a Verbose toggle.
- Latency bars for Ping and Bufferbloat, Applied DNS pills, and ISP DoT refusal hints.

### Changed
- Replace the 5-icon Home mode bar with a single-row mode selector and action sheet.
- Move floating notices to a compact pill above the bottom dock and replace routine save toasts with inline feedback.
- Refine Liquid Glass and Matte surface contrast, Light Glass backdrop, and Wi-Fi/Mobile detail sheets.

### Fixed
- Fix Delta Jitter truncation, History scroll jumps, and dialog exit text ghosting.
- Allow DNS A/B comparisons across different winning resolvers and sanitize Bufferbloat hostnames.

## v4.4.3

- Unify hairline dividers across Light, Dark, and AMOLED themes.
- Increase bottom dock scrim opacity to prevent scrolled text bleed-through.
- Block ghost touches on TopBar controls when a toast is visible.
- Align the Apps Rescan button, concentric corners, and cold-start window backgrounds.
- Fix Vietnamese catalog copy parity and narrow-screen card wrapping.

## v4.4.2

- Standardize typography scale and segmented tab sizing across all screens.
- Move floating notices to the TopBar safe band with swipe-up dismiss.
- Unify Measure rows, monochrome Diagnostics icons, and paired report action buttons.

## v4.4.1

- Show `Sun Network Manager` and live daemon PID in the Home top bar.
- Remove the redundant Reapply button from the Home mode bar.
- Span odd trailing tiles full-width in 2-column detail and metric grids.
- Tune Liquid Glass card translucency and slim the floating toast pill.

## v4.4.0

- Replace pastel icon tiles with monochrome vector icons across Home, Tools, Diagnostics, and Settings.
- Standardize button, chip, and confirmation dialog layouts.
- Calm Light mode backdrops and move floating notices above the bottom dock.

## v4.3.0

### Changed

- Redesigned the companion app with a two-layer Liquid Glass and tactile Matte surface hierarchy, inset floating half-sheets with hardware backdrop blur on Android 12+, and spring-driven motion that settles to 0 Hz idle.
- Upgraded the Live Traffic chart with distinct RX/TX series colors, dual gradient area fills, and subtle reference gridlines.
- Added visual mini-previews and clearer backdrop differentiation to the Glass Backdrop picker, plus refreshed action controls across Home, Tools, and Diagnostics.

### Fixed

- Fixed pinned and assigned apps falling back to letter placeholders instead of loading real launcher icons on the Apps tab.
- Fixed save and copy notices shifting page layouts by moving transient feedback into a floating overlay toast.
- Fixed package ID truncation, inline info button spacing on toggle rows, duplicate close controls in Auto Tune, Apps header double padding, and binary KiB/MiB consistency in Diagnostics.

## v4.2.1

### Fixed

- Fixed radio and DNS hook handling, daemon diagnostics, and IPC/socket stability across network transitions.
- Fixed companion app state preservation, accessibility labels, list scrolling, and offline recovery prompts.
- Fixed binary size units (KiB/MiB), low-latency status badges, and legacy configuration import compatibility.

### Changed

- Updated documentation and localized strings for Fast download mode, idle behavior, and Wi-Fi low-latency details.

## v4.2.0

### Changed

- Restored one-tap mode selection on Home, with Auto above the four manual modes.
- Moved notices below the app bar so they no longer cover traffic charts.
- Grouped the activity log controls and added result summaries to the measurement list.

### Fixed

- Removed duplicate Cancel buttons during Bufferbloat and Auto Tune runs.

## v4.1.0
- **Full Audit Remediation (91/91 Findings):** Resolved all High, Medium, and Low findings across the native C daemon, JNI/IPC bridge, shell installer/radio hooks, Android Companion App, and CI/release pipeline.
- **Native Daemon & Kernel Integrity:** Hardened MQ leaf qdisc preflight/rollback, route metric ownership verification, Wi-Fi profile association and tethering guards, atomic config commit/reconciliation, and shutdown restoration reporting while preserving the 0 Hz idle invariant.
- **Cross-Layer Reliability:** Fixed Auto Tune revision/recovery races, VPN trial isolation, Wi-Fi profile inheritance, Private DNS undo verification, Quick Settings tile apply/restore status accuracy, and stale log/state invalidation.
- **Companion App UX/UI Refresh:** Improved typography and contrast, grouped Tools into labeled sections, replaced native alert dialogs with GlassDialog structured import summaries, added a compact Reapply action in ModeBar, and expanded deterministic JVM UI contract tests (180/180 passing).
- **Zero-Permission Release Enforcement:** Stripped implicit AndroidX dynamic-receiver permission from release builds and added automated `aapt2` zero-permission packaging checks.

## v4.0.2

### Changed

- Preserve specific DoT probe failure reasons, unify discovered kernel TCP algorithm names across picker and diagnostics export, clarify DNS Race as TCP/853 connection latency, and harden CI release signing, contract scope, metadata, English release-note and VM checkpoint gates

### Fixed

- Guard Companion APK uninstallation with verified ownership and signer checks, preserve saved settings on transient missing kernel TCP algorithms, bound daemon child reaping and screen-off IPC recovery, propagate JNI listener startup failures, track live subscription readiness with stale-state handling, discard mixed-route DNS Race samples, and unify safe bottom insets

## v4.0.1

### Changed

- Eliminated cold-start blue backdrop flash with a neutral obsidian-slate fallback and cached last operating mode and thermal state until daemon telemetry connects.
- Unified titled card headers to a consistent 48dp band without header dividers, softened row dividers to symmetric 0.5dp hairlines, and unified Home metrics as borderless tonal tiles.
- Slimmed `ScreenSegments` controls, scaled floating dock width proportionally across screen widths with stronger scrim backing, and reinforced Light theme system bar contrast.

## v4.0.0

### Added

- Rebuild Companion UX/UI on a 3-layer responsive Design System with 4 breakpoints and 8dp/4dp layout grid

### Changed

- Separate Liquid Glass layers (CONTENT, CONTROL, CHROME) with <=2 container depths, Edge-to-Edge WindowInsets, dynamic Floating Dock clearance, and 48dp touch targets with 8dp separation

### Fixed

- Eliminate ad-hoc screen paddings, ChoicePills last-chip scroll drift, and badged setting row truncation at 1.30x font scale

## v3.9.3

### Changed

- Restored symmetric vertical glass lighting and v3.8.0 concentric geometry (24 dp cards / 12 dp inset / 12 dp nested tiles), aligned all header controls to zero pixel drift across every screen, added snapped zero-stub filter chip layout, stabilized quick profile row heights, and decoded Wi-Fi 4/5/6/6E/7 generation directly from nl80211 station rates.

### Fixed

- Raised TCP retransmission sample floors in both daemon (128 outbound segments) and Companion (8 KiB/s TX / 32 KiB/s total) to eliminate low-traffic false loss alerts, hardened strong-link Wi-Fi Signal Guard against minor RX drop bursts, and fixed disabled glass button alpha tinting.

## v3.9.2

### Changed

- Rebuilt Companion geometry tokens in LiquidTheme for exact concentric corners (22 dp cards / 14 dp inset / 8 dp inner tiles and controls), unified 0.75 dp hairlines, compact floating bottom dock, slim concentric LiquidSwitch, top scroll edge fade, uniform 2x2 grids, and edge-to-edge filter chips.

### Fixed

- Excluded Qualcomm IPA control links (rmnet_ipa*) from diagnostic Qdisc checks after live verification on Xiaomi 15 Ultra, aligned Diagnostics scroll tests, and added vertical dividers to connection address columns.

## v3.9.1

### Changed

- Refined Light and Dark Liquid Glass surfaces, expanded the floating bottom dock with equal-width slots and scrim backing, harmonized card header spacing, and aligned documentation, changelog, and skill guides.

### Fixed

- Bounded Signal Guard recovery polling while Companion is open, reported restored scene state during pause, separated RX/TX drop reset detection, rolled back boot-primed Qdisc when disable or remove markers exist, verified Companion APK bytes on install, and hid standby low-latency badges when disabled.

## v3.9.0

### Changed

- Moved section titles into their cards, aligned card and dialog corners, and made multiline information buttons easier to tap.
- Improved caption readability and clarified standby and locked queue states.

### Fixed

- Preserved Signal Guard protection when Auto drops to Eco or the screen turns off. Cleared old retransmission samples on interface changes and prevented a single loss sample from immediately reactivating protection after recovery.
- Corrected readback when protected queues already match, when an advanced queue option differs, and when a standby interface has an identifiable queue.
- Deferred queue changes under VPN, preserved kernel errors in diagnostics, and cleared obsolete IPv6 window errors when the active path changed.
- Restored the original TCP retry limit when a new limit exceeds it. Retried reading the original IPv4 TTL after a failed boot read and reported subsequent TTL drift.
- Fixed clipped scrolling and repeated availability labels in Kernel Reference.

## v3.8.0

### Changed

- Refined Home screen spacing, unified device metadata, and converted TCP parameters into a compact grid.
- Balanced the Activity Log header and filter bar, and localized all runtime activity and error entries in English and Vietnamese.
- Moved long inline notices into compact info dialogs, rebalanced System settings, and polished wording across both languages.
- Updated the Vietnamese README to match the concise English guide.

### Fixed

- Stabilized Weak Signal Guard recovery hysteresis and preserved guard state across same-interface route updates to prevent log flapping.

## v3.7.0

### Changed

- Reduced background processing during routine status checks and Companion replies.

- Redesigned settings rows with compact inline info cues and clearer explanations across English and Vietnamese.
- Upgraded all four Liquid Glass backdrops across Dark, Light, and AMOLED themes while keeping 0 Hz idle behavior.
- Added live mode switches, Wi-Fi profile changes, guard transitions, and kernel apply results to the Activity Log.

### Fixed

- Stabilized low-traffic TCP retransmit status on the Home screen.
- Preserved underlying errors on route lookup failures and reported daemon event-loop and boot-time queue priming failures.

## v3.6.3

### Fixed

- Cleaned up Liquid Glass borders and removed stray shadows on translucent controls.

## v3.6.2

### Changed

- Improved the readability of long addresses in Diagnostics and made the log-clear confirmation safer.

### Fixed

- Improved display detection on Qualcomm devices and prevented queue priming while disabling the module.
- Removed faint halos around Liquid Glass controls.

## v3.6.1

### Changed

- Refined Liquid Glass surfaces and exposed more kernel-supported TCP algorithms in Settings.

### Fixed

- Skipped unsupported queue disciplines in Auto-Tune, corrected DNS Race endpoints, and avoided misleading loss readings during light traffic.

<details>
<summary>Earlier releases</summary>

## v3.6.0

### Added

- Live Home throughput sparkline and delta TCP retransmission rate badge sampled only while the Companion app is open and the screen is on.
- Optional IPv4 TTL override (1-255 with quick presets and custom input) that snapshots the ROM boot default and restores it automatically on disable, pause, or uninstall.
- Handover-only VoWiFi registration guard with live status indicator to protect active Wi-Fi calling sessions without idle polling.
- Optional Gaming Wi-Fi low-latency framework mode with journal-backed automatic release when leaving games, turning off the screen, pausing, or disconnecting.

### Fixed

- Reduced the kernel counter reads needed by Wi-Fi Signal Guard.
- Prevented a daemon control-loop livelock and premature status publication while waiting on Wi-Fi framework checks during resume and startup.
- Resolved Android 8-12 backdrop crossfade stalls under reduced motion, removed per-frame gradient allocations in segmented controls, and guarded Diagnostics actions against same-frame double taps.

## v3.5.2

### Changed

- Improved Liquid Glass ambient backdrop pacing across 60 Hz to 165 Hz+ and LTPO displays to reduce idle UI thread wakeups without hardcoding refresh rates.
- Changed the standalone backend diagnostic check to print to console output by default and save a report file to Downloads only when explicitly requested.

### Fixed

- Fixed Quick Settings Tile occasionally staying on an optimistic state when the daemon timed out, disconnected, or entered reboot-pending mode.
- Fixed Companion telemetry not reflecting stale status or expired signal readings when consecutive daemon snapshots were unchanged.
- Fixed app scanning failing on devices with malformed OEM or split-APK package resources.
- Fixed stale picker and confirmation dialogs in Tools reappearing after reconnecting to the daemon.
- Fixed diagnostic and debug log export cache races and prevented empty files from being left behind when saving fails.
- Fixed module installer error propagation and removed an outdated fallback version label during installation.

## v3.5.1

### Changed

- Tightened code quality, static analysis, and runtime efficiency across the daemon, module scripts, and Companion app while keeping 0 Hz idle behavior.
- Refined Companion UI rendering, touch targets, and English/Vietnamese micro-typography for clearer diagnostics and smoother interaction.

### Fixed

- Hardened daemon lock recording, configuration persistence, and file export handling against interrupted writes and filesystem edge cases.
- Fixed signed zero latency formatting (+0.0 ms / -0.0 ms) in network tools and aligned Quick Settings tile status updates.
- Corrected legacy configuration backup filename documentation and remaining Private DNS description text.

## v3.5.0

### Added

- Support for Quad9 and Control D in Private DNS selection and one-tap DNS Race apply, matching all five benchmarked DNS providers.

### Changed

- Standardized TCP congestion control selection to the five Android-supported algorithms (bbr3, bbr, cubic, westwood, and reno), removing obsolete aliases.
- Refined Vietnamese and English copy, unit spacing, and punctuation across the Companion app for consistent display.
- Hardened configuration writes, log rotation, and release verification for improved reliability across Android storage layers.

### Fixed

- Eliminated background 1 Hz UI polling on the Diagnostics screen and idle backdrop redraws on Android 8–12 to preserve true 0 Hz idle rendering.
- Fixed Private DNS verification, Auto-Tune error handling, and RAM unit formatting in the Companion app.
- Fixed uninstall verification when the Companion helper script is unavailable on Android.

## v3.4.0

### Changed

- Preserved active probe comparisons, benchmark history, app search filters, and Auto-Tune progress across screen rotations and theme or language changes.
- Refined nested card, tile, banner, and dialog corner geometry for consistent concentric spacing across screens.
- Reduced Compose layout overhead and added a size-bounded app icon cache with automatic memory trimming for smoother scrolling in Apps.
- Polished the Telemetry Aurora backdrop on Android 8–12 with smooth layered gradients, one-shot mode crossfades, and 0 Hz idle rendering.
- Reduced the size of the Companion app by removing unused translations.

### Fixed

- Removed duplicate Hotspot and Battery Eco status banners on Home when the matching guard chip is already visible.
- Prevented rapid double-taps from opening overlapping system file pickers when saving diagnostic reports or debug logs.

## v3.3.3

### Changed

- Improved Light-mode thermal meter contrast to meet WCAG 3:1 legibility across matte, glass, and track surfaces.
- Enlarged 14 interactive controls to meet the 48 dp minimum touch target size.
- Updated English and Vietnamese labels, Wi-Fi profile queue guidance, and README documentation to match current features and export filenames.
- Expanded diagnostic reports with Hotspot, Battery Eco, cellular signal guard, and privacy-safe Wi-Fi profile status.

### Fixed

- Fixed Auto-Tune so trials, rollback, and applying the winning configuration target the active Per-Wi-Fi Profile when one overrides global Wi-Fi settings.
- Fixed Auto-Tune rollback persistence across app restarts and displayed apply errors directly inside the Auto-Tune dialog.
- Preserved exact Wi-Fi SSID whitespace so networks with leading or trailing spaces are no longer merged when editing profiles.
- Fixed Quick Settings Tile dialog lifecycle, Light/Dark theme synchronization, and post-action status readback after applying changes.
- Fixed diagnostic report and debug log export failures showing the wrong configuration error message.
- Fixed timed-out background jobs potentially stalling companion communication by reaping terminated processes without blocking.

## v3.3.2

### Added

- Export a timestamped copy of the debug log directly from the Debug log screen.

### Changed

- Home shows shorter status and TSQ backoff notices. Tap a notice for details. Two active guards are shown by name, with a count for any others.
- English and Vietnamese labels on Home, Tools, and Settings are shorter and more consistent.
- Diagnostic reports use local time, omit unavailable error codes, and show “None” when there are no warnings.
- Compatibility reports use the Sun Network Manager name, and the background debug log is saved as `snm-debug.log`.

### Fixed

- Brief screen wakes and always-on display transitions no longer flood the debug log overnight. Network, profile, backoff, and interactive screen changes are still recorded.

## v3.3.1

### Added

- Added live queue compatibility warnings in the per-Wi-Fi profile editor and expanded Private DNS provider matching in DNS Latency Race.

### Changed

- Upgraded the SNM Quick Settings tile to open a quick mode picker dialog (Auto, Gaming, Power Save, Pause/Resume) with an Open SNM action, and made long-pressing the tile open the app directly.

### Fixed

- Improved Auto-Tune reliability with immediate abort on live network route changes and automatic baseline recovery after temporary disconnects.
- Hardened tethering, battery eco, cellular signal guards, Wi-Fi roaming stability, and background task timeout handling.

## v3.3.0

### Added

- Added Hotspot and Tethering Guard to pause aggressive route tuning while sharing your connection and resume cleanly afterward.
- Added Low-Battery Eco Guard with a configurable 5%–50% threshold when unplugged.
- Added Per-Network Wi-Fi Profiles (up to 16 SSID/BSSID rules) to override TCP, Qdisc, CWND, and Wi-Fi lease per network.
- Added DNS Latency Race with 1-tap Private DNS apply across 5 public resolvers while keeping zero Internet permission in the app.
- Added Auto-Tune Benchmark Wizard to test compatible TCP and Qdisc pairs, score results, and roll back safely on cancel.
- Added Local Benchmark History (up to 50 sessions) with cross-session A/B comparison.
- Added Quick Settings Tile for 1-tap pause/resume and App Shortcuts for DNS Race, Auto-Tune, and Diagnostics.

### Changed

- Expanded Adaptive Cellular Signal Guard with mobile signal quality and packet-loss protection.

## v3.2.4

### Changed

- Extended Auto TCP fallback through Westwood and Reno.
- Standardized diagnostic report export and clipboard names to `snm-diag` across the Companion app.

### Fixed

- Reduced unnecessary background debug log and state writes during brief screen-off and AOD pulses while keeping instant unlock response and 0 Hz idle.
- Improved CWND/RWND rollback when route metrics change within the same routing table.
- Hardened installer, boot, Action, and Companion lock scripts across `mksh` and BusyBox shells.

## v3.2.3

### Changed

- Redesigned the module installer banner for Sun Network Manager (SNM) with clean 42-column alignment, auto-detected root manager, and device/kernel summary.
- Updated Action and Uninstall script messages to match the Sun Network Manager branding.

## v3.2.2

### Changed

- Unified thermal bar and indicator colors cleanly across Light, Dark, and AMOLED themes without harsh outlines or muddy text.
- Calibrated 4-tier temperature thresholds for battery, CPU, GPU, and Wi-Fi to match modern flagship chips.
- Finished Sun Network Manager branding in the top bar, config export filenames, and Vietnamese labels.

## v3.2.1

### Added

- Added a `1280×640` (`2:1`) module banner for KernelSU Next and compatible module managers.

### Changed

- Rebranded to **Sun Network Manager (SNM)** with a compact `SNM` launcher label while preserving package and module IDs for seamless in-place upgrades.
- Replaced the launcher icon with a 3-layer Liquid Glass adaptive icon tailored for HyperOS 4 and Android 17 Monochrome Themed Icons.

## v3.2.0

### Changed

- Redesigned toast notices to block background text bleed, tint their status dot for success, warnings, and errors, and dismiss on swipe down.
- Replaced generic failures with specific error messages for offline daemon states, pending reboots, and invalid configuration fields.
- Unified button sizing, borders, and disabled states across every screen and theme.
- Kept dialog close buttons aligned on multi-line titles and shifted dialogs above the keyboard while typing.
- Added Android SoC name fallback in the hardware card when daemon telemetry is blank, and tinted the Support copy button green on confirmation.

### Fixed

- Autonomous TSQ guard did not run on network switches while the screen was off.
- Switching networks or losing a route could leave CWND/RWND values on the previous routing table.
- Route rollback could target the wrong entry when a duplicate default route appeared.
- A failed daemon startup left the boot-primed default Qdisc unrestored.
- Mobile interfaces with explicit MQ queues could overwrite Wi-Fi's default Qdisc.
- Rejected reapply or resume configs could clear an active restore request.
- Bufferbloat tests could stay stuck on "Running" if the worker exited early, or reject valid HTTP headers with trailing spaces.
- Rapid taps on the battery thermal controls could flicker back to an older value.
- Importing or recovering a config could leave the header stuck on "Applying…".
- Backgrounding the app flickered app icons and showed a false "Route changed" banner in Tools.

## v3.1.0

### Changed

- Replaced the text mode buttons on Home with a compact icon bar and a single-line active mode badge showing the resolved Auto sub-mode.
- Updated dialogs with a frosted top-right close button and an anti-bleed layer so background text never shows through.
- Resolved commercial SoC names (Snapdragon, Dimensity, Exynos, Tensor, Kirin) offline on Home while keeping raw IDs in diagnostic exports.
- Polished Vietnamese labels across operating modes, hardware/network cards, and A/B loss deltas.
- Reset Tools A/B comparison baseline automatically when switching test type, target, or network, using `speed.cloudflare.com` as the default load placeholder.

## v3.0.0

### Added

- Rebuilt the Companion app from scratch in Jetpack Compose over a local Unix socket and 16 KiB-aligned JNI bridge.

### Changed

- Switched TCP and Qdisc labels to raw kernel names (`bbr3`, `fq`, `fq_codel`, `cake`), ranked by priority, and added a missing-module section in Kernel Reference.
- Cut glass rendering to a single shader pass, defaulted to static Soft Wash (0 Hz), and paused animated backdrops when hidden or covered.
- Reduced idle CPU and storage writes by scoping UI updates, skipping unchanged background status writes, and speeding up kernel capability checks.
- Shared TSQ conflict backoff across Auto mode switches and refined `cake` handling on Driver MQ.

### Fixed

- Companion could stall after an upgrade on encrypted (FBE) devices until storage unlocked.
- Closing the app right after launch could hang a queued request.
- Unknown battery temperatures showed a misleading green badge.
- Improved Xiaomi AOD detection and stopped caching missed foreground app lookups.

## v2.7.10

- Replaced the embedded WebView with native Home, Apps, Tools, and Settings screens
- Switched to optical vector icons, cleaner row heights, and faster glass effects
- Fixed Xiaomi AOD detection so background Auto stays idle during AOD without getting stuck on screen-off
- Fixed stale config on reconnect, late battery sensor discovery, failed startup rollback, and cached Apps data when package scanning fails

## v2.7.9

- Prioritized Restore and Pause over pending network handover waits
- Cleaned up advanced Qdisc hints, moved Settings notices to the top, and tightened animations
- Fixed lingering install locks, large queue buffer reads, CWND guard display during saves, and Apps search/filter behavior

## v2.7.8

- Restored original network settings right away when the module is disabled or marked for removal
- Scoped Qdisc updates and Dual Wi-Fi rollback strictly to module-owned routes and interfaces
- Fixed pending Wi-Fi lease recovery, thermal hysteresis on read errors or 0°C readings, CWND cleanup on restart, and stuck bridge requests

## v2.7.7

- Added a cached-data warning when an app rescan fails and improved focus outlines on older WebViews
- Preserved the latest thermal limit across tab switches, handled cold battery readings accurately, and retried interrupted Bufferbloat downloads
- Blocked Companion installs on disabled modules and updated OTA metadata only after the release ZIP is live

## v2.7.6

- Added sliding tab indicators and tap-to-copy feedback in the Support dialog
- Matched app modes, quick profiles, and thermal presets to clearer color coding
- Fixed temperature jumps during rapid edits, clipped modal notices, and flashing log lists

## v2.7.5

- Gave all five operating modes distinct colors with a sliding indicator
- Highlighted the active network profile, moved hardware details up, and fixed the gray top-bar status tint

## v2.7.4

- Improved contrast and text wrapping on narrow screens
- Applied deep-sleep limits before going idle on screen-off/AOD, blocked writes after disable/remove, and kept Private DNS rollback running if the app disconnects
- Recognized additional cellular interfaces and improved older WebView rendering

## v2.7.3

- Improved theme contrast, touch targets, keyboard navigation, and landscape/split-screen readability
- Cut redundant telemetry updates and fixed theme/keyboard alignment when opening Companion

## v2.7.2

- Back now closes overlays first, then returns to Home; larger touch targets and reduced-motion support
- Fixed thermal cooldown under slow background sampling, multiline freezer app detection, optional TCP retry rollback, and IPv6 RA safety
- Blocked Restore while an apply is still pending and rejected malformed HTTP responses in Bufferbloat

## v2.7.1

- Fixed dark/AMOLED switch visibility, bumped tight controls to 40 px, and merged Kernel Reference and Support tabs
- Reused interface counters and stopped rescanning absent GPU/Wi-Fi thermal zones
- Fixed premature Bufferbloat aborts, Companion watchdog resets, log deduplication, and Quick Profile takeover

## v2.7.0

- Added compact temperature bars on Home, Bufferbloat A+ to D grades, a cancel button, and a second load server
- Grouped Ping, Bufferbloat, and DoT into one tabbed panel and batched debug log writes

## v2.6.2

- Background Auto now backs off from 2 to 5 to 15 seconds as the connection stabilizes and uses tmpfs locks instead of flash
- Improved theme contrast and touch targets, fixed profile takeover when CWND is on, and stopped rescanning missing skin sensors

## v2.6.1

- Added boot-time Qdisc priming for compatible MQ queues and named the chosen Qdisc in reboot notices

## v2.6.0

- Added live event-driven status updates in Companion and mid-test Bufferbloat readouts
- Fixed Wi-Fi diagnostics after roaming and repeated Qdisc refreshes while waiting on VPN

## v2.5.6

- Routed public probes over active VPNs and blocked Private DNS changes while a VPN is up
- Synced system bars with the app theme, added visible system apps, and fixed transient Wi-Fi power-save errors

## v2.5.5

- Changing a network setting or tapping Reapply now reclaims ownership after external edits while keeping original values for Restore

## v2.5.4

- Hid half-loaded Home cards on launch and clarified why hardware MQ limits choices to Auto and `fq`
- Fixed System theme tracking, battery cooldown badges, and hidden internal IPA interfaces

## v2.5.3

- Added cellular CLAT support for IPv4 probes and longer Bufferbloat/Private DNS timeouts
- Fixed initial TCP windows after Wi-Fi roaming, repeated log entries after clearing, and HyperOS overlay filtering

## v2.5.2

- Filtered repeated secondary Wi-Fi events, read channel frequency before applying windows, and improved narrow-screen contrast
- Fixed Dual Wi-Fi restore loops and kept thermal recovery working across screen changes

## v2.5.1

- Removed periodic idle polling, added worker restart backoff, and bounded the app icon cache
- Fixed config picker imports, Back navigation, and upgrades via Action

## v2.5.0

- Switched Companion to an app-owned Unix socket with peer verification and bundled the APK inside the module ZIP

## v2.4.0

- Shipped the standalone Companion app with real app icons, Android document picker for backups/reports, and shared release checksums

## v2.3.2

- Switched Home modes to icon buttons, aligned 320 px temperature rows, and added HTTP throughput to Bufferbloat results
- Unified segmented controls, rounded corners, and AMOLED delete contrast

## v2.3.1

- Added a 0.5°C battery thermal bar with presets and redesigned Home with a 2×2 TCP metrics grid
- Ranked TCP/Qdisc pickers, disabled incompatible MQ options, and loaded real app labels

## v2.3.0

- Added VPN protection for initial TCP windows (pauses while connected, resumes 5 seconds after disconnect)
- Fixed narrow-screen TSQ wrapping and missing app icons on first load

## v2.2.6

- Added installed app icons and a Support dialog with GitHub, Telegram, and offline QR codes
- Reorganized daemon vs. routing controls and added a startup note to empty logs

## v2.2.5

- Added a folder browser for backups and diagnostic reports and pinned the three Settings tabs

## v2.2.4

- Added a filename clear button, shorter default export names, and system file picker for imports

## v2.2.3

- Added custom backup filenames with overwrite confirmation and Dual Wi-Fi deferral details
- Fixed CWND status on pause/restore and keyboard dismissal on app sheets

## v2.2.2

- Added Dual Wi-Fi protection (restores Wi-Fi CWND, pauses Gaming Wi-Fi lease, resumes after 15 seconds on single Wi-Fi)

## v2.2.1

- Tidied mobile radio readouts and Kernel Reference ordering
- Fixed Light theme override, TCP low-latency leases under Auto, debounced thermal saves, and Quick Profile highlights when paused

## v2.2.0

- Added Quick Profiles (*Maximum speed*, *Gaming / Low latency*, *Balanced & battery saving*) and live ROM sysctl toggles
- Reworked Auto TCP priority, Kernel Reference, Private DNS card, and colored Bufferbloat results

## v2.1.2

- Fixed Driver MQ reboot notices, 15-second mobile radio refreshes, loss-capped Bufferbloat grades, and skipping DoT on local DNS

## v2.1.1

- Unified all pickers into a shared bottom sheet and fixed page scroll after closing menus

## v2.1.0

- Added the 8-layer compatibility report, privacy-filtered diagnostic exports, and broader SoC/sensor support
- Excluded CLAT/VPN from physical tuning and required full TLS verification before changing Private DNS

## v2.0.2

- Fixed Wi-Fi AP detection from BSS cache, RSSI preservation, and paused/recommended labels

## v2.0.1

- Fixed AP BSSID lookup, Bufferbloat delta rounding, and standby mobile readback

## v2.0.0

- Added live thermal, TSQ, link, and lease readback plus a separate boot Qdisc switch
- Left Wi-Fi power save to Android by default (opt-in Gaming lease), tuned 2.4 GHz CWND, and improved Signal Guard recovery

## v1.9.4

- Fixed mobile radio parsing on `mksh`, eSIM slot detection, and Cloudflare Bufferbloat streaming limits

## v1.9.3

- Added on-demand Bufferbloat testing, Home A/B latency comparison, and live LTE/5G signal refresh

## v1.9.2

- Added JSON backup export/import, DoT `TCP/853` checks, disable/remove markers, and safer uninstall recovery

## v1.9.1

- Fixed gateway-only ping metrics, standby link labels, Driver MQ status on Home, and device RAM display

## v1.9.0

- Added Wi-Fi diagnostics, custom ping targets, read-only Private DNS + DoT checks, and collapsible route details

## v1.8.1

- Explained Auto TCP/Qdisc choices in details, moved CAKE Diffserv to segmented buttons, and showed the running daemon version

## v1.8.0

- Added optional Gaming Wi-Fi/TCP leases, separate IPv4/IPv6 initial windows, PIE/FQ-PIE, MTU quantum, CAKE Diffserv, and KSU OTA updates
- Defaulted optional leases, route windows, and advanced Qdisc tweaks to off on fresh installs

## v1.7.0

- Replaced hardcoded device profiles with live kernel TCP/Qdisc detection and added cellular/VPN handover handling

## v1.6.1

- Shipped the C11 Netlink daemon with 16 KiB ARM64 alignment, refined EN/VI UI, and fixed diagnostic exports

</details>

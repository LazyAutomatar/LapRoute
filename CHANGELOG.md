# Changelog

All notable changes to **LapRoute** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [2.2.0] - 2026-12-15

### Added
- **Signed releases with a pinned updater:** The app and installer are Authenticode-signed. The updater checks the installer's signature against the pinned LapRoute publisher certificate as well as its SHA-256 checksum, and keeps the file locked from the last check until it starts.
- **Edit and replace routes:** Load a route into the form, change it and replace it in one step. If the new route fails, the original is put back.
- **Undo a delete:** The result bar offers to restore the route you just deleted.
- **Paste a route command:** Pasting a `route add` command fills every field.
- **Network change notice:** A pill appears when adapters or addresses change, so you know to refresh.
- **Saved preferences:** Theme, display scale and ping timeout are kept between sessions, and the form survives the Administrator relaunch (including an edit in progress).

### Changed
- Routes are read through the Windows IP Helper API, with `route print` as a fallback, and inactive persistent routes are shown.
- Status colours, badges and the delete button use theme colours, so Light mode keeps its contrast.
- The window works at narrow widths; title-bar extras hide as space runs out.
- Shorter, sentence-case labels and calmer headings across Route Manager, Settings and About.

### Fixed
- A Replace that only changed the gateway could report success when nothing had changed.
- A temporary route could be shown as persistent when a stored persistent route used the same prefix with another gateway.
- `route.exe` failure text is treated as a failure even when its exit code is 0.
- After a timed-out add that actually landed, Replace no longer restores the old route alongside the new one.
- Prefix lengths such as `-0` or `+24` were accepted; `/0` with a non-zero destination is now an error.
- A bad CIDR showed two errors; the settings file is now written atomically.

---

## [2.1.0] - 2026-12-07

### Added
- **Halvonia Fluent Desktop Redesign:** Migrated the entire desktop interface to Avalonia UI 11 and FluentAvalonia for crisp hardware-accelerated rendering, unified 32px form controls, monospace address columns, and vector iconography.
- **3-Way Synchronized Theme & Auto-DPI Scaling:** Added synchronized **System Default**, **Dark**, and **Light** theme switching across the title bar toggle and Settings view, automatic display scaling adaptation for 125%–175%+ monitors, a header zoom pill, and keyboard shortcuts (`Ctrl +`, `Ctrl -`, `Ctrl 0`).
- **Startup Auto-Update Check & Title-Bar Pill:** Automatically checks official releases after launch and displays a clickable **Update** pill in the title bar when a newer release is available.
- **Hardened In-App Auto-Updater:** Added zero-API-rate-limit release manifest verification enforcing HTTPS origin locking, mandatory SHA-256 checksum validation, Windows executable signature verification, atomic staged downloads, and silent background upgrades.
- **4-Card About & Changelog History View:** Added embedded offline release changelog history, incoming release note preview, support links, and Buy Me a Coffee integration.

### Changed
- **Non-Blocking Elevation Workflow:** Launches directly in safe read-only inspection mode so engineers can audit adapters, routing tables, pre-flight checks, and ICMP pings immediately, with one-click Administrator elevation when modifying kernel routes.

---

## [2.0.1] - 2026-10-25

### Added
- **Compact About Access & Quick Navigation:** Added streamlined navigation between the Route Manager and About & System workspace.
- **Enhanced Subnet Address Ping Diagnostics:** Added automatic detection in ICMP testing to warn cleanly when a network base address (`.0`) or default route (`0.0.0.0`) is supplied instead of a host IP.
- **Expanded Verification Coverage:** Added comprehensive unit tests for route parsing, CIDR netmask overrides, and duplicate adapter address handling.

### Fixed
- **Multi-Adapter Empty IPv4 Safety:** Resolved crashes when multiple disconnected or virtual network adapters reported empty IPv4 addresses.
- **CIDR Netmask Override:** Fixed destination CIDR parsing (such as `10.20.0.0/16`) so it cleanly overrides the default `/24` subnet mask.
- **Persistent Route Deletion Cleanup:** Automatically inspects persistent registry entries when deleting a route by destination so persistent routes are purged cleanly.
- **Light Mode Button Contrast:** Improved action button foreground contrast in Light Mode.

---

## [2.0.0] - 2026-10-17

### Added
- **Native .NET 8 Desktop Architecture:** Rebuilt LapRoute as a standalone single-file Windows desktop utility with zero external runtime dependencies.
- **Real-Time Pre-Flight Validation Engine:**
  - Contiguous subnet mask validation using bitwise contiguity checks.
  - Host-bit detection in network destinations with one-click alignment to the network base address or `/32` host route.
  - Off-subnet gateway detection comparing next-hop addresses against the selected adapter subnet.
  - Safety warnings for Loopback (`127.0.0.0/8`), Multicast (`224.0.0.0/4`), Broadcast (`255.255.255.255`), and Default Gateway (`0.0.0.0/0`) entries.
  - Active routing table collision and alternate-gateway overlap warnings.
- **Multi-NIC Adapter Discovery & Gateway Cloning:** Live enumeration of Ethernet, Wi-Fi, and virtual adapters with one-click default gateway cloning.
- **ICMP Ping Diagnostics & Batch Export:** Built-in asynchronous ICMP reachability testing and elevation-guarded `.bat` recovery script export.

---

## [1.0.0] - 2026-08-13

### Added
- Initial route table inspection and add/delete route utility release.

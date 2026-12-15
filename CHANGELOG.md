# Changelog

All notable changes to **LapRoute** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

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

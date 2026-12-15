<img src="Assets/app.png" alt="LapRoute" width="80">

# LapRoute

[![Version](https://img.shields.io/badge/version-2.2.0-0078D4.svg)](CHANGELOG.md)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20%7C%20Server-555555.svg)](#downloads)
[![Runtime](https://img.shields.io/badge/.NET-8.0%20Self--Contained-512BD4.svg)](#downloads)
[![License](https://img.shields.io/badge/license-Freeware%20EULA-brightgreen.svg)](LICENSE.md)
[![Developer](https://img.shields.io/badge/developer-Yash%20Nalawde-blue.svg)](#support-and-license)

---

Inspect active Windows IPv4 routing tables, validate subnet masks and gateway reachability in real time, and orchestrate multi-NIC routes from one desktop utility. Built for network engineers and system administrators managing split-tunnel VPNs, dual-NIC field workstations, and lab subnets, LapRoute runs pre-flight diagnostics before any kernel route change and exports elevation-guarded `.bat` recovery scripts.

[Downloads](#downloads) · [Quickstart](#quick-start) · [Feature Guide](#feature-guide) · [Pre-Flight Diagnostics](#pre-flight-diagnostics) · [Recovery Exports](#exports) · [Updates](#review-changes-before-upgrading) · [Changelog](CHANGELOG.md) · [Support](#support-and-license)

<a id="screenshots"></a>

| Dark | Light |
|:---:|:---:|
| ![LapRoute Route Manager with active IPv4 routes and pre-flight diagnostics (Dark)](Assets/screenshots/laproute-routes-dark.png) | ![LapRoute Route Manager with active IPv4 routes and pre-flight diagnostics (Light)](Assets/screenshots/laproute-routes-light.png) |

*Route Manager in v2.1.0 with synthetic routing entries. Live pre-flight diagnostics evaluate CIDR notation, netmask contiguity, host-bit alignment, and active table overlaps before you commit a route.*

<a id="changelog"></a>

> [!NOTE]
> **What's New in v2.2.0**
> - **Signed installer and pinned updater:** The setup package and app are Authenticode-signed. Updates install only when the SHA-256 checksum matches and the installer is signed by the LapRoute publisher certificate, and the file stays locked between the check and launch.
> - **Safer add, replace and delete:** Every change is checked against a fresh read of the routing table, including the gateway. Replace rolls back only when the new route really is missing, and keeps its editing mode across the Administrator relaunch.
> - **Stricter input checks:** Rejects signed or malformed prefix lengths, refuses `/0` for anything but `0.0.0.0`, warns when a CIDR overrides the mask field, and flags a gateway that is a subnet's network or broadcast address.
> - **Accurate route table:** Reads routes through the Windows IP Helper API, shows inactive persistent routes, and keeps temporary and persistent routes with the same prefix apart.
> - **Calmer, theme-aware interface:** Status colours follow Dark, Light and System themes; the window works down to narrow widths; settings and your form are kept between sessions.
> - [View complete release history in the Changelog](CHANGELOG.md)

---

## Feature guide

| If you want to... | Open this part of the app | What to look for |
| :--- | :--- | :--- |
| Inspect and filter active IPv4 routes | **Route Manager → Active Routing Table** | [Route classification, filters, and context actions](#multi-nic-routing-and-filtering) |
| Validate a subnet mask or CIDR prefix | **Route Manager → Route Configuration** | [Pre-flight diagnostics matrix and quick CIDR pills](#pre-flight-diagnostics) |
| Clone a NIC gateway or tune metric | **Route Manager → Target Interface (Adapter)** | [Use adapter gateway, metric priority, and `-p` persistence](#multi-nic-routing-and-filtering) |
| Test gateway or target reachability | **Route Manager → Test Ping** | [ICMP latency checks and `.0` subnet protection](#icmp-path-diagnostics) |
| Save custom routes for disaster recovery | **Route Manager → Export (.bat)** | [Elevation-guarded batch recovery script](#exports) |
| Adjust theme, DPI zoom, or ping timeout | **Settings** | [3-way theme sync and high-DPI display scaling](#appearance-and-scaling) |
| Preview release notes or verify updates | **About** | [Offline changelog history and SHA-256 updater](#review-changes-before-upgrading) |

---

<a id="downloads"></a>

## Download and install

All Windows packages are **100% self-contained** and bundle the .NET 8 desktop runtime—no external SDK or runtime installation is required on the target machine.

| Platform | Architecture | Package (v2.1.0) | How to Start |
| :--- | :--- | :--- | :--- |
| **Windows** | x64 (Installer) | [`LapRoute_Setup.exe`](https://github.com/LazyAutomatar/LapRoute/releases/download/v2.1.0/LapRoute_Setup.exe) | Run the setup wizard; launches from Start Menu or Desktop shortcut. |
| **Windows** | x64 (Portable ZIP) | [`LapRoute-win-x64.zip`](https://github.com/LazyAutomatar/LapRoute/releases/download/v2.1.0/LapRoute-win-x64.zip) | Extract the archive to any folder and run `LapRoute.exe`. |
| **Windows** | x64 (Standalone EXE) | [`LapRoute.exe`](https://github.com/LazyAutomatar/LapRoute/releases/download/v2.1.0/LapRoute.exe) | Run the single-file executable directly from disk or USB media. |

[View all releases and SHA-256 manifests](https://github.com/LazyAutomatar/LapRoute/releases)

> [!TIP]
> - **Appearance & Display Scaling:** Toggle **Dark / Light** mode from the title bar or choose **Follow Windows** under **Settings → Appearance & Display Scaling**. Use <kbd>Ctrl</kbd> + <kbd>+</kbd>, <kbd>Ctrl</kbd> + <kbd>-</kbd>, <kbd>Ctrl</kbd> + <kbd>0</kbd>, or the header zoom pill to scale on high-DPI laptops.
> - **Checksum Verification & SmartScreen:** Windows builds signed with a development certificate may display a SmartScreen prompt; click *More info → Run anyway* after verifying `Get-FileHash .\LapRoute_Setup.exe -Algorithm SHA256` against the official [`update_manifest.json`](https://github.com/LazyAutomatar/LapRoute/releases/download/v2.1.0/update_manifest.json).

---

<a id="quick-start"></a>

## Run your first route check

```text
┌──────────────────────┐      ┌──────────────────────────┐      ┌──────────────────────────┐
│ 1. Inspect & Target  │ ───► │ 2. Pre-Flight Validation │ ───► │ 3. Commit & Export       │
│ NICs & Kernel Routes │      │ CIDR, Contiguity, Overlap│      │ UAC Guard & .bat Backup  │
└──────────────────────┘      └──────────────────────────┘      └──────────────────────────┘
```

The walkthrough below uses documentation IPv4 prefixes (`198.51.100.0/24` and `192.0.2.1`) from RFC 5737. Substitute the destination subnet and next-hop gateway for your own network environment.

1. **Launch and Inspect Active Routes:** Open **Route Manager**. LapRoute reads active network adapters and kernel IPv4 routes immediately in safe read-only mode without requiring UAC elevation on startup.
2. **Select Adapter & Define Target Route:** Choose a specific interface under **Target Interface (Adapter)** (or keep **Auto**), enter `198.51.100.0/24` in **Destination IP / CIDR**, and click **Use adapter gateway** (or enter `192.0.2.1`) in **Gateway IP**.
3. **Review Pre-Flight Diagnostics & Ping:** Check the **Pre-Flight Diagnostics** panel on the right to confirm mask contiguity, subnet reachability, and absence of route shadowing. Click **Test Ping** to verify ICMP reachability to the next-hop gateway.
4. **Commit & Export Recovery Script:** Check **Persistent (-p)** if the route must survive reboots, set an optional **Metric (optional)** priority (`1–9999`), and click **Add Route** (accepting UAC elevation if prompted). Click **Export (.bat)** to save a standalone recovery script.

> [!IMPORTANT]
> **Enterprise Safety Policy:**
> LapRoute performs zero configuration mutations during startup inspection or pre-flight validation. Adding or deleting routes—including deleting the default gateway (`0.0.0.0/0`)—triggers explicit confirmation prompts and requires Windows Administrator privileges.

---

<a id="pre-flight-diagnostics"></a>

## Pre-flight diagnostics

Before executing any change against the Windows IP stack, LapRoute evaluates all parameters in real time on every keystroke:

| Diagnostic Phase | Check Performed | Resolution / Safeguard |
| :--- | :--- | :--- |
| **IPv4 Format & CIDR Parser** | Validates dotted-decimal octets (`0–255`) and `/0`–`/32` prefix notation in Destination or Mask | Automatically converts CIDR notation (e.g., `/16` → `255.255.0.0`) |
| **Mask Contiguity** | Evaluates binary 1s followed strictly by 0s across all 32 bits | Rejects non-contiguous masks such as `255.255.0.255` |
| **Host-Bit Alignment** | Evaluates $$(IP \land \text{Mask}) \stackrel{?}{=} IP$$ | Flags unmasked host bits and offers one-click normalization to the network base address or a `/32` host route |
| **Gateway Validation** | Rejects `0.0.0.0`, loopback (`127.0.0.0/8`), multicast (`224.0.0.0/4`), broadcast (`255.255.255.255`), and self-loop next hops | Blocks invalid static route gateways before execution |
| **Adapter Subnet Reachability** | Compares the gateway IP against the selected interface's IPv4 subnet and operational link status | Warns if the gateway is off-subnet or the selected NIC is currently Down |
| **Metric Bounds** | Validates numeric priority between `1` and `9999` | Prevents out-of-range Windows route metric errors |
| **Route Conflict & Overlap** | Queries the live active table for duplicate `(Destination, Netmask)` pairs | Warns about identical route duplication or alternate-gateway multipath overrides |
| **Default Route Guard** | Detects configuration or deletion targeting `0.0.0.0/0` | Prompts with a critical warning to prevent accidental loss of external connectivity |

---

<a id="multi-nic-routing-and-filtering"></a>

## Multi-NIC routing and filtering

- **Live Adapter Enumeration:** Displays interface index, friendly adapter name, IPv4 address, default gateway, and link status (`Up` / `Down`) for Ethernet, Wi-Fi, and virtual VPN adapters.
- **Quick CIDR Pills:** One-click `/32` (host), `/24`, `/16`, and `/8` mask presets directly beneath **Subnet Mask**.
- **Route Classification & Filters:** Categorizes kernel entries with semantic badges (**Default**, **Custom**, **Persistent**, **Multicast**, **Broadcast**, **System**) and instant filter pills (**All**, **Custom**, **Persistent**) plus live search across destination, mask, gateway, interface IP, adapter name, and CIDR.
- **Right-Click Context Actions:** Double-click any row (or right-click) to **Fill Parameters into Form**, **Copy Route Command** (`route [-p] add ...`), **Ping Gateway**, **Ping Destination**, or **Delete Route**.

### ICMP path diagnostics

**Test Ping** checks next-hop gateway and target destination latency using configurable ICMP timeouts (default `1500 ms` under **Settings**). When a destination ends in `.0` with a non-`/32` netmask (or `0.0.0.0`), LapRoute notifies you that it is a network base address rather than wasting time timing out on a non-host address.

---

<a id="appearance-and-scaling"></a>

## Appearance and display scaling

- **3-Way Synchronized Theme Engine:** Switch between **Follow Windows**, **Dark**, and **Light** from either the title-bar toggle pill or **Settings → Appearance & Display Scaling**. Changes sync bidirectionally with Windows OS theme transitions.
- **Automatic High-DPI Adaptation:** Automatically compensates on high-scaling displays (`>= 135%` → `85%` UI scale; `>= 175%` → `75%` UI scale) while offering manual presets (`75%`–`125%`) and on-the-fly zoom shortcuts (<kbd>Ctrl</kbd> + <kbd>+</kbd>, <kbd>Ctrl</kbd> + <kbd>-</kbd>, <kbd>Ctrl</kbd> + <kbd>0</kbd>).

---

<a id="exports"></a>

## Recovery exports

Click **Export (.bat)** in the **Route Manager** header to save all active custom and persistent routes into a standalone Windows batch script (`LapRoute_Export_YYYYMMDD_HHMMSS.bat`). Generated scripts include an automatic elevation check before applying routes:

```bat
@echo off
:: LapRoute - Network Route Export Script
net session >nul 2>&1
if %errorLevel% neq 0 (
    echo Error: Please run this script as Administrator!
    pause
    exit /b 1
)

echo Adding route: 198.51.100.0 mask 255.255.255.0 via 192.0.2.1...
route -p add 198.51.100.0 mask 255.255.255.0 192.0.2.1 METRIC 15
```

---

<a id="review-changes-before-upgrading"></a>

## Updates and release verification

LapRoute checks the official GitHub Releases manifest silently 2 seconds after startup and displays an **Update vX.Y.Z** pill in the title bar when an upgrade is available. Clicking the pill opens **About**, where you can inspect incoming release notes, review the **Release Changelog & History**, and trigger **Review Update → Download & Install** (which enforces HTTPS origin locking to `LazyAutomatar/LapRoute`, mandatory SHA-256 digest verification, an Authenticode signature check pinned to the LapRoute publisher certificate, PE executable header checks, and silent background upgrades).

<details>
<summary><b>View Settings, About, and the release changelog</b></summary>

| Dark | Light |
|:---:|:---:|
| ![LapRoute Settings (Dark)](Assets/screenshots/laproute-settings-dark.png) | ![LapRoute Settings (Light)](Assets/screenshots/laproute-settings-light.png) |
| ![About LapRoute (Dark)](Assets/screenshots/laproute-about-dark.png) | ![About LapRoute (Light)](Assets/screenshots/laproute-about-light.png) |
| ![About LapRoute expanded changelog (Dark)](Assets/screenshots/laproute-about-changelog-dark.png) | ![About LapRoute expanded changelog (Light)](Assets/screenshots/laproute-about-changelog-light.png) |

</details>

---

<a id="support-and-license"></a>

## Support and license

**LapRoute** is closed-source freeware created and maintained by **Yash Nalawde**. Personal and commercial use and redistribution of unmodified official binary packages are permitted under the [License](LICENSE.md) and [EULA](EULA.txt).

- **Bug Reports & Feature Requests:** Include your LapRoute version, Windows build, and sanitized route details (`%APPDATA%\LapRoute\Logs\laproute.log` can be opened from **About → Open logs folder**).
- **Issue Tracker:** [GitHub Issues](https://github.com/LazyAutomatar/LapRoute/issues)
- **Repository:** [LazyAutomatar/LapRoute](https://github.com/LazyAutomatar/LapRoute)
- **Connect & Support:** [LinkedIn](https://www.linkedin.com/in/yash-nalawde) · [Buy Me a Coffee](https://buymeacoffee.com/yashn0303)

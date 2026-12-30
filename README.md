<div align="center">

# Lazarian v3.0.0

**Delegate Windows work in natural language. Keep the owner in control.**

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-0078D6?logo=windows&logoColor=white)](#architecture)
[![Release](https://img.shields.io/badge/Release-v3.0.0-6366F1)](docs/GITHUB_RELEASE_v3.0.0.md)
[![Protocol](https://img.shields.io/badge/Protocol-MCP-10B981)](#architecture)
[![Security](https://img.shields.io/badge/Auth-WebAuthn%20Passkey%20%2B%20Session%200-F59E0B)](SECURITY.md)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-blue)](LICENSE)

[Українська версія](README.uk.md) · [Security](SECURITY.md) · [Changelog](CHANGELOG.md) · [Project story](docs/LAZARIAN_STORY.md)

</div>

## Interface

<table>
  <tr>
    <td align="center" valign="top">
      <strong>Desktop Control Panel</strong><br>
      <img src="docs/images/01-desktop-ui.png" width="540" alt="Lazarian desktop control panel showing AUTO, STOP and four operator slots">
    </td>
    <td align="center" valign="top">
      <strong>Mobile PWA v15</strong><br>
      <img src="docs/images/02-pwa-mobile.png" width="200" alt="Mobile PWA preview with operator slots, STOP and DDC/CI monitor control">
    </td>
  </tr>
</table>

<p align="center">
  <strong>Settings &amp; Security Defaults</strong><br>
  <img src="docs/images/03-settings-behavior.png" width="540" alt="Lazarian settings showing boot policy, owner pause and standard privileges"><br>
  <em>Owner-controlled behavior, pause timing and standard privileges.</em>
</p>

> **Note:** These are safe offline interface previews using illustrative state. The mobile preview combines controls from the Control and Actions views. No real URLs, keys, QR codes, or personal data are displayed.

---

## What is Lazarian?

Lazarian is a multi-AI Windows desktop-control system using Model Context Protocol (MCP). It was designed for the owner's own workstation, allowing ChatGPT, Claude, Google Gemini and other authorized agents to assist with ordinary desktop work under a separate security authority.

- **Session 0 Guard:** a dedicated Windows service authorizes managed actions. An AI worker does not own its own permissions.
- **Instant human takeover:** physical keyboard or mouse input pauses managed AI control (`OWNER_PAUSED`). A persistent `STOP` latch gives the owner emergency control.
- **Smartphone PWA v15:** WebAuthn passkey-protected owner controls; hardware DDC/CI monitor power, configurable auto-dark behavior and offline Wake-on-LAN support where the network and hardware permit it.
- **Four operator slots and AUTO leases:** separate, identifiable managed operators, including distinct observation and control permissions.
- **Smart local ActionBatch v3.0:** up to 35 authorized steps; local UI-element selection, focus checks, idle detection, visual change verification and execution timing.
- **Vision and accessibility:** native 720p / 1080p / 1440p capture, UI Automation, OCR, multi-monitor movement, Unicode typing, multi-stroke drawing, and GIF/MP4 screen clips. Availability depends on the operator and client.
- **Private Windows package:** `LazarianSetup-3.0.0.exe` includes a guided setup wizard. It is not available for public download here.

## Architecture

```mermaid
flowchart LR
    Phone["Owner smartphone · PWA v15 · Passkey"] --> Guard["LazarianGuard · Session 0"]
    UI["Owner desktop UI"] --> Guard
    Agents["Authorized AI operator slots"] --> Gate["Separate MCP execution channels"]
    Gate <-->|"Authorization and state"| Guard
    Gate --> Work["User desktop · permitted tasks"]
    Input["Physical keyboard and mouse"] --> Overlay["Interactive session overlay"]
    Overlay --> Guard
    Guard --> Gate
```

The guard maintains centralized control state; interactive-session components provide feedback and owner priority. Managed requests are checked against the active policy. HTTPS, authenticated operators, separated permissions, scoped execution and auditable outcomes define the trust boundaries. Production network addresses, configuration and implementation details are deliberately excluded.

## Project Status

**v3.0.0 is in daily production use on the maintainer's own workstation.** This public repository records the official documentation, architecture, version history and release verification. The source code and installer remain private.

| Release verification (maintainer's published release record) | Result |
| --- | --- |
| `dotnet build` | 0 warnings / 0 errors (0W/0E) |
| `pytest` | 41/41 PASS |
| `verify_release.py` | 6/6 PASS |
| Desktop UI self-test | PASS (UK/EN; 100%, 125%, 150% DPI) |

These are recorded release checks, not independently reproduced builds from this documentation repository. Historical v2.1.0 live testing includes partial results; see the QA matrix.

## Security model

Lazarian defaults to STOP after restart and standard operator privileges. Physical input has priority; auto-resume and automatic operator scheduling are explicit owner choices. Sensitive administration requires owner authorization and trusted components. Elevated operator privileges weaken isolation; use standard privileges whenever possible.

Read [SECURITY.md](SECURITY.md) for scope, controls, limitations and responsible disclosure. Automation is intended only for systems and tasks the owner has authorized.

## Documentation

- [v3.0.0 release record and private installer checksum](docs/GITHUB_RELEASE_v3.0.0.md)
- [Version history](CHANGELOG.md)
- [Historical live QA matrix, v2.1.0](docs/QA_MATRIX_v2.1.0.md)
- [AI operator guidance, v3.0](docs/AI_OPERATOR_PROMPTS_v3.md)
- [Project story and chronology](docs/LAZARIAN_STORY.md)

## Attribution and license

Created by **Elzar (Elzar4ik)** with the assistance of AI tools. The dated release documentation records the project's development; it does not assert that no similar system predates it.

**All rights reserved.** See [LICENSE](LICENSE).

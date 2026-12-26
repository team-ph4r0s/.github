<div align="center">

<img src="https://raw.githubusercontent.com/team-ph4r0s/.github/main/profile/banner.svg" alt="Team Pharos — open-source security, privacy and local AI tools" width="100%">

<br>

<h1>Team Pharos</h1>

<p>
  <strong>English</strong>
  &nbsp;·&nbsp;
  <a href="https://github.com/team-ph4r0s/.github/blob/main/profile/README.ru.md">Русский</a>
</p>

<p>
  <strong>Open-source security, privacy, and local-first infrastructure.</strong><br>
  Focused software you can inspect, self-host, and run without hidden cloud dependencies.
</p>

<p>
  <a href="#public-projects"><img src="https://img.shields.io/badge/public_projects-5-14224a?style=for-the-badge&logo=github&logoColor=ffd978" alt="5 public projects"></a>
  <a href="https://github.com/team-ph4r0s/AtelierContacts"><img src="https://img.shields.io/badge/Pharos_Suite-v1.0.0-1D5BD6?style=for-the-badge&logo=android&logoColor=white" alt="Pharos Suite v1.0.0"></a>
  <a href="https://app.lava.top/pharosteam"><img src="https://img.shields.io/badge/Support_on-Lava.top-ffd978?style=for-the-badge&labelColor=14224a" alt="Support on Lava.top"></a>
</p>

</div>

## Principles

Named after the Lighthouse of Alexandria, Pharos builds public software for people who keep control over their files, devices, and servers.

- **Open by default** — source code, build configuration, and security assumptions remain public.
- **Zero trust** — untrusted documents and remote endpoints are isolated until verified.
- **Self-hosted & local-first** — data, keys, and workflows stay on hardware you control.
- **No hidden telemetry** — no ad SDKs, tracking pixels, or silent background reporting.

The index below lists **public repositories only**.

## Public projects

| Project | Summary | Stack | Version | License |
|:--|:--|:--|:--:|:--:|
| [**Pharos Suite**](https://github.com/team-ph4r0s/AtelierContacts) | Six offline-first Android workspace apps on shared core modules with opt-in E2EE sync. | Android · Kotlin · Gradle | `v1.0.0` | GPL-3.0-or-later (+ §7(b)) |
| [**land.inc**](https://github.com/team-ph4r0s/land.inc) | Local 2.5D studio for observing and orchestrating 6 AI coding CLIs with anti-ban guardrails. | Win · macOS · Linux · Node.js · PixiJS | `v2.0.0`* | GPL-3.0-or-later (+ §7(b)) |
| [**Velafall Panel**](https://github.com/ghostoftheeleven/velafall-panel) | Self-hosted server panel (formerly Dementia Panel) with SSH, optional agent, and plugin catalog. | Linux · Windows · Node.js · React | `v0.3.60` | MIT |
| [**Arca**](https://github.com/team-ph4r0s/arca) | Zero-trust document viewer and sanitizer inside a disposable Rust/WebAssembly sandbox. | Android · iOS · Rust · Wasm | `v0.8.1` | AGPL-3.0-only |
| [**MPEI.Hub**](https://github.com/team-ph4r0s/mpei-next) | Privacy-first NRU MPEI companion with offline schedules, BARS 2FA, and campus map. | Android · iOS · Kotlin Multiplatform | `v0.5.6` | MIT |

<sub>* Latest published GitHub release tag for <code>land.inc</code> is currently <code>v1.4</code> pending the <code>v2.0.0</code> release push.</sub>

---

## 1. [Pharos Suite](https://github.com/team-ph4r0s/AtelierContacts)

**Six offline-first Android apps built on shared core modules.** Zero telemetry, no Google Play Services, and compact R8 `offline` release APKs (`1.95–2.44 MB` per app). Ships in two build flavors: `offline` (no `INTERNET`, `ACCESS_NETWORK_STATE`, or `USE_EXACT_ALARM` permissions) and `standard` (opt-in client-side E2EE sync using `PHAR02` / streaming `AES-256-GCM`, compatible with `ATEL01`: Google Drive `appDataFolder`, Yandex Disk, Nextcloud/WebDAV, and Proton Drive SAF Bridge).

[![Latest release](https://img.shields.io/github/v/release/team-ph4r0s/AtelierContacts?style=flat-square&label=release&color=ffd978&labelColor=14224a)](https://github.com/team-ph4r0s/AtelierContacts/releases/latest)
[![Android](https://img.shields.io/badge/Android-API_26%E2%80%9336-34A853?style=flat-square&logo=android&logoColor=white)](https://github.com/team-ph4r0s/AtelierContacts)
[![JDK](https://img.shields.io/badge/JDK-17%2B-14224a?style=flat-square)](https://github.com/team-ph4r0s/AtelierContacts)
[![License](https://img.shields.io/badge/license-GPL--3.0--or--later_%2B_%C2%A77(b)-14224a?style=flat-square)](https://github.com/team-ph4r0s/AtelierContacts/blob/main/LICENSE)

<table>
<tr>
<td align="center" width="16.66%" valign="top">
  <img src="https://raw.githubusercontent.com/team-ph4r0s/AtelierContacts/main/docs/assets/icons/contacts.png" alt="PharosContacts icon" width="56" height="56"><br>
  <strong>PharosContacts</strong><br>
  <sub>COBALT · <code>#1D5BD6</code></sub><br>
  <sub>Offline address book and contact records.</sub>
</td>
<td align="center" width="16.66%" valign="top">
  <img src="https://raw.githubusercontent.com/team-ph4r0s/AtelierContacts/main/docs/assets/icons/dialer.png" alt="PharosDialer icon" width="56" height="56"><br>
  <strong>PharosDialer</strong><br>
  <sub>EMERALD · <code>#0B7550</code></sub><br>
  <sub>Phone dialer and keypad without trackers.</sub>
</td>
<td align="center" width="16.66%" valign="top">
  <img src="https://raw.githubusercontent.com/team-ph4r0s/AtelierContacts/main/docs/assets/icons/calendar.png" alt="PharosCalendar icon" width="56" height="56"><br>
  <strong>PharosCalendar</strong><br>
  <sub>TEAL · <code>#0B7A8C</code></sub><br>
  <sub>Local calendar, month view, and events.</sub>
</td>
<td align="center" width="16.66%" valign="top">
  <img src="https://raw.githubusercontent.com/team-ph4r0s/AtelierContacts/main/docs/assets/icons/notes.png" alt="PharosNotes icon" width="56" height="56"><br>
  <strong>PharosNotes</strong><br>
  <sub>AMBER · <code>#9C580C</code></sub><br>
  <sub>Private notes with local-first storage.</sub>
</td>
<td align="center" width="16.66%" valign="top">
  <img src="https://raw.githubusercontent.com/team-ph4r0s/AtelierContacts/main/docs/assets/icons/clock.png" alt="PharosClock icon" width="56" height="56"><br>
  <strong>PharosClock</strong><br>
  <sub>INDIGO · <code>#3B4FD8</code></sub><br>
  <sub>Alarms and timekeeping on device.</sub>
</td>
<td align="center" width="16.66%" valign="top">
  <img src="https://raw.githubusercontent.com/team-ph4r0s/AtelierContacts/main/docs/assets/icons/files.png" alt="PharosFiles icon" width="56" height="56"><br>
  <strong>PharosFiles</strong><br>
  <sub>SLATE · <code>#334155</code></sub><br>
  <sub>Local file browser and manager.</sub>
</td>
</tr>
</table>

<table>
<tr>
<td align="center" width="33.33%">
  <img src="https://raw.githubusercontent.com/team-ph4r0s/AtelierContacts/main/docs/screenshots/contacts-light.png" alt="PharosContacts light theme screenshot" width="100%"><br>
  <sub>PharosContacts (light)</sub>
</td>
<td align="center" width="33.33%">
  <img src="https://raw.githubusercontent.com/team-ph4r0s/AtelierContacts/main/docs/screenshots/dialer-keypad.png" alt="PharosDialer keypad screenshot" width="100%"><br>
  <sub>PharosDialer keypad</sub>
</td>
<td align="center" width="33.33%">
  <img src="https://raw.githubusercontent.com/team-ph4r0s/AtelierContacts/main/docs/screenshots/calendar-month.png" alt="PharosCalendar month view screenshot" width="100%"><br>
  <sub>PharosCalendar month</sub>
</td>
</tr>
<tr>
<td align="center" width="33.33%">
  <img src="https://raw.githubusercontent.com/team-ph4r0s/AtelierContacts/main/docs/screenshots/notes-dark.png" alt="PharosNotes dark theme screenshot" width="100%"><br>
  <sub>PharosNotes (dark)</sub>
</td>
<td align="center" width="33.33%">
  <img src="https://raw.githubusercontent.com/team-ph4r0s/AtelierContacts/main/docs/screenshots/clock-alarms.png" alt="PharosClock alarms screenshot" width="100%"><br>
  <sub>PharosClock alarms</sub>
</td>
<td align="center" width="33.33%">
  <img src="https://raw.githubusercontent.com/team-ph4r0s/AtelierContacts/main/docs/screenshots/files-browse.png" alt="PharosFiles browser screenshot" width="100%"><br>
  <sub>PharosFiles browser</sub>
</td>
</tr>
</table>

<sub>Shared modules: <code>:core:design</code> · <code>:core:common</code> · <code>:core:crypto</code> · <code>:core:sync</code> · <code>:core:interop</code></sub>

<div align="center">

[**Repository**](https://github.com/team-ph4r0s/AtelierContacts) &nbsp;·&nbsp;
[**Releases**](https://github.com/team-ph4r0s/AtelierContacts/releases/latest) &nbsp;·&nbsp;
[License](https://github.com/team-ph4r0s/AtelierContacts/blob/main/LICENSE) &nbsp;·&nbsp;
[Notice](https://github.com/team-ph4r0s/AtelierContacts/blob/main/NOTICE)

</div>

---

## 2. [land.inc](https://github.com/team-ph4r0s/land.inc)

**A local 2.5D studio for observing and coordinating AI coding agents.** land.inc renders active sessions across a PixiJS 8 studio (Mineral Studio light and Night Drafting dark themes, with Office, Campus, and Garden views plus a non-WebGL fallback) and runs strictly on your own machine without a separate cloud backend.

[![Version](https://img.shields.io/badge/version-2.0.0-ffd978?style=flat-square&labelColor=14224a)](https://github.com/team-ph4r0s/land.inc)
[![Node.js](https://img.shields.io/badge/Node.js-24%2B-339933?style=flat-square&logo=nodedotjs&logoColor=white)](https://github.com/team-ph4r0s/land.inc)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://github.com/team-ph4r0s/land.inc)
[![PixiJS](https://img.shields.io/badge/PixiJS-8-E72264?style=flat-square&logo=pixijs&logoColor=white)](https://github.com/team-ph4r0s/land.inc)
[![License](https://img.shields.io/badge/license-GPL--3.0--or--later_%2B_%C2%A77(b)-14224a?style=flat-square)](https://github.com/team-ph4r0s/land.inc/blob/main/LICENSE)

<table>
<tr>
<td width="50%" valign="top">

**6 AI providers out of the box**<br>
<sub>Claude Code, Codex, Antigravity, Gemini CLI, Ollama (local HTTP), and Devin CLI (SWE-2.1).</sub>

**Cross-AI Orchestration**<br>
<sub>Five modes: <code>orchestrator</code>, <code>sequential</code>, <code>critic-loop</code>, <code>council</code>, and <code>manager</code>. The pipeline builder opens <strong>empty by default</strong>; an optional preset pairs Gemini with Devin SWE-2.1 Max and pauses at a Human Approval Gate before file writes.</sub>

</td>
<td width="50%" valign="top">

**Anti-Ban guardrails**<br>
<sub>Uses official local CLIs (or local Ollama HTTP) only — no OAuth token extraction or proxying. Safe profile limits each provider to 1 active task with ±15% jitter pauses, immediate halt and cooldown on <code>429</code>/quota exhaustion, and explicit approval before write stages.</sub>

**Live Limits (`L`)**<br>
<sub>Passive quota window telemetry from official CLIs, local hourly/daily counters, cooldown state, and optional soft budgets per provider.</sub>

</td>
</tr>
</table>

> **Local security & MCP:** Loopback-only daemon (`127.0.0.1`) with same-origin token auth (`POST /api/token` + `Sec-WebSocket-Protocol`), isolated `LAND_HOME` (`~/.land`), atomic `0o600` JSON writes, and built-in `markitdown`, `context-budget`, `strategic-compact`, and `agentic-shield` tools.

<sub>Platforms: Windows, macOS, Linux (<code>start-office.command</code>, <code>start-office.sh</code>, <code>Открыть офис.cmd</code>).</sub>

<div align="center">

[**Repository**](https://github.com/team-ph4r0s/land.inc) &nbsp;·&nbsp;
[Documentation](https://github.com/team-ph4r0s/land.inc#readme) &nbsp;·&nbsp;
[Changelog](https://github.com/team-ph4r0s/land.inc/blob/main/CHANGELOG.md) &nbsp;·&nbsp;
[License](https://github.com/team-ph4r0s/land.inc/blob/main/LICENSE) &nbsp;·&nbsp;
[Notice](https://github.com/team-ph4r0s/land.inc/blob/main/NOTICE) &nbsp;·&nbsp;
[Releases](https://github.com/team-ph4r0s/land.inc/releases)

</div>

---

## 3. [Velafall Panel](https://github.com/ghostoftheeleven/velafall-panel)

> **Formerly Dementia Panel.** The old URL (`team-ph4r0s/dementia-panel`) redirects here (HTTP 301), and automatic migration from Dementia/Demension has been supported since `v0.3.39`.

**Self-hosted server management panel for Linux and Windows.** Operate nodes agentlessly over SSH or attach the optional [`velafall-agent`](https://github.com/ghostoftheeleven/velafall-agent) (HTTPS metrics + opt-in WSS jobs).

[![Latest release](https://img.shields.io/github/v/release/ghostoftheeleven/velafall-panel?style=flat-square&label=release&color=ffd978&labelColor=14224a)](https://github.com/ghostoftheeleven/velafall-panel/releases/latest)
[![Node.js](https://img.shields.io/badge/Node.js-%E2%89%A522.13-339933?style=flat-square&logo=nodedotjs&logoColor=white)](https://github.com/ghostoftheeleven/velafall-panel)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://github.com/ghostoftheeleven/velafall-panel)
[![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)](https://github.com/ghostoftheeleven/velafall-panel)
[![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)](https://github.com/ghostoftheeleven/velafall-panel)
[![License](https://img.shields.io/badge/license-MIT-14224a?style=flat-square)](https://github.com/ghostoftheeleven/velafall-panel/blob/main/LICENSE)

<table>
<tr>
<td width="50%" valign="top">

**Agentless SSH & optional agent**<br>
<sub>Supports Ubuntu, Debian, and AlmaLinux (<code>x86_64</code>; ARM64 for VLESS Reality and bridge nodes) plus Windows 10/11 / Server 2016+ (x64 via WinSW).</sub>

**Plugin SDK v5/v6 catalog**<br>
<sub>Runtime plugins via <a href="https://github.com/ghostoftheeleven/velafall-plugins">velafall-plugins</a>: AmneziaWG, VLESS Reality, Sirena mini-SIEM, Caddy Manager, AdGuard Home, Stalwart Mail, Midnight Protocol, RustDesk Server, and Docker apps.</sub>

</td>
<td width="50%" valign="top">

**Access control & security**<br>
<sub>RBAC (Admin, Operator, Guest), scoped API keys, TOTP 2FA, and PWA web interface backed by Express and SQLite.</sub>

**Monitoring & encrypted backups**<br>
<sub>Core host monitoring, Uptime checks, and AES-256-GCM encrypted backups to Yandex Disk, Google Drive, WebDAV, S3, or local storage.</sub>

</td>
</tr>
</table>

<div align="center">

[**Repository**](https://github.com/ghostoftheeleven/velafall-panel) &nbsp;·&nbsp;
[velafall-agent](https://github.com/ghostoftheeleven/velafall-agent) &nbsp;·&nbsp;
[velafall-plugins](https://github.com/ghostoftheeleven/velafall-plugins) &nbsp;·&nbsp;
[English docs](https://github.com/ghostoftheeleven/velafall-panel/blob/main/README.en.md) &nbsp;·&nbsp;
[Plugins](https://github.com/ghostoftheeleven/velafall-panel/blob/main/docs/plugins.md) &nbsp;·&nbsp;
[Security](https://github.com/ghostoftheeleven/velafall-panel/blob/main/docs/security.md) &nbsp;·&nbsp;
[Backups](https://github.com/ghostoftheeleven/velafall-panel/blob/main/docs/backups.md) &nbsp;·&nbsp;
[Migration](https://github.com/ghostoftheeleven/velafall-panel/blob/main/docs/migration.md) &nbsp;·&nbsp;
[Windows](https://github.com/ghostoftheeleven/velafall-panel/blob/main/docs/windows.md)

</div>

---

## 4. [Arca](https://github.com/team-ph4r0s/arca)

**Zero-trust document viewer and sanitizer for untrusted files.** Arca parses Office, OpenDocument, PDF, RTF, Outlook, Visio, Access, and image files inside a disposable Safe Rust / `wasmi` WebAssembly sandbox (ABI v9), explains detected threats, and writes clean copies with zero telemetry.

[![Latest release](https://img.shields.io/github/v/release/team-ph4r0s/arca?style=flat-square&label=release&color=ffd978&labelColor=14224a)](https://github.com/team-ph4r0s/arca/releases/latest)
[![Safe Rust](https://img.shields.io/badge/Safe_Rust-1.97-000000?style=flat-square&logo=rust&logoColor=white)](https://github.com/team-ph4r0s/arca)
[![WebAssembly](https://img.shields.io/badge/WebAssembly-wasmi-654FF0?style=flat-square&logo=webassembly&logoColor=white)](https://github.com/team-ph4r0s/arca)
[![Android](https://img.shields.io/badge/Android-8%E2%80%9316-34A853?style=flat-square&logo=android&logoColor=white)](https://github.com/team-ph4r0s/arca/blob/main/docs/ANDROID.md)
[![iOS](https://img.shields.io/badge/iOS-16%2B-000000?style=flat-square&logo=apple&logoColor=white)](https://github.com/team-ph4r0s/arca/blob/main/app/README.md)
[![License](https://img.shields.io/badge/license-AGPL--3.0--only-14224a?style=flat-square)](https://github.com/team-ph4r0s/arca/blob/main/LICENSE)

<table>
<tr>
<td width="50%" valign="top">

**Memory-safe core**<br>
<sub>Written in Safe Rust (Edition 2024) with <code>#![forbid(unsafe_code)]</code> and strict resource limits.</sub>

**Disposable Wasm sandbox**<br>
<sub>The <code>wasmi</code> guest receives no network, disk, clock, or IPC access. Memory is cleared when analysis ends.</sub>

</td>
<td width="50%" valign="top">

**Threat inspection**<br>
<sub>Flags macros, scripts, external templates, tracking pixels, dangerous URI schemes, hidden content, and metadata.</sub>

**Sterile copies**<br>
<sub>Strips active content and metadata, re-encodes raster images as fresh PNGs, and re-verifies the output.</sub>

</td>
</tr>
</table>

> **Honest verdicts:** `Clean` is assigned only when every byte has been recognized. Anything ambiguous remains `Unverified`.

<div align="center">

[**Repository**](https://github.com/team-ph4r0s/arca) &nbsp;·&nbsp;
[**Download release**](https://github.com/team-ph4r0s/arca/releases/latest) &nbsp;·&nbsp;
[Architecture](https://github.com/team-ph4r0s/arca/blob/main/docs/ARCHITECTURE.md) &nbsp;·&nbsp;
[Threat model](https://github.com/team-ph4r0s/arca/blob/main/docs/SECURITY_THREAT_MODEL.md) &nbsp;·&nbsp;
[Malware lab](https://github.com/team-ph4r0s/arca/blob/main/tests/malware-test/README.md) &nbsp;·&nbsp;
[iOS](https://github.com/team-ph4r0s/arca/blob/main/app/README.md)

</div>

---

## 5. [MPEI.Hub](https://github.com/team-ph4r0s/mpei-next)

**Privacy-first companion app for NRU "MPEI" students and faculty.** Built with Kotlin and Compose Multiplatform for Android 8.0+ (`minSdk 26`, `targetSdk 36`, `ru.mpei.hub`) and iOS 15.0+ (`ru.mpei.hub`), based on MpeiX (Copyright (c) 2021 Anton Kolomeytsev / `@tonykolomeytsev`).

[![Latest release](https://img.shields.io/github/v/release/team-ph4r0s/mpei-next?style=flat-square&label=release&color=ffd978&labelColor=14224a)](https://github.com/team-ph4r0s/mpei-next/releases/latest)
[![Kotlin](https://img.shields.io/badge/Kotlin-Multiplatform-7F52FF?style=flat-square&logo=kotlin&logoColor=white)](https://github.com/team-ph4r0s/mpei-next)
[![Android](https://img.shields.io/badge/Android-8.0%2B-34A853?style=flat-square&logo=android&logoColor=white)](https://github.com/team-ph4r0s/mpei-next)
[![iOS](https://img.shields.io/badge/iOS-15.0%2B-000000?style=flat-square&logo=apple&logoColor=white)](https://github.com/team-ph4r0s/mpei-next/blob/main/docs/IOS.md)
[![License](https://img.shields.io/badge/license-MIT-14224a?style=flat-square)](https://github.com/team-ph4r0s/mpei-next/blob/main/LICENSE)

<table>
<tr>
<td width="50%" valign="top">

**Offline-first schedule**<br>
<sub>Reads the official MPEI API directly with local caching and change notifications.</sub>

**BARS with 2FA**<br>
<sub>Account access supporting TOTP authenticators, messenger, and email verification flows.</sub>

</td>
<td width="50%" valign="top">

**Offline campus map**<br>
<sub>OpenStreetMap-based navigation without Google Play Services or external API keys.</sub>

**Adaptive UI & zero trackers**<br>
<sub>Material 3 interface with no Firebase, analytics, advertising SDKs, or crash telemetry.</sub>

</td>
</tr>
</table>

<div align="center">

[**Repository**](https://github.com/team-ph4r0s/mpei-next) &nbsp;·&nbsp;
[**Download release**](https://github.com/team-ph4r0s/mpei-next/releases/latest) &nbsp;·&nbsp;
[English README](https://github.com/team-ph4r0s/mpei-next/blob/main/README.en.md) &nbsp;·&nbsp;
[Documentation](https://github.com/team-ph4r0s/mpei-next/tree/main/docs) &nbsp;·&nbsp;
[Releases](https://github.com/team-ph4r0s/mpei-next/releases)

</div>

---

## How to contribute & Security

| Action | Details |
|:--|:--|
| **Star a repository** | Helps independent open-source work reach more people. |
| **Report a bug** | Open an issue in the relevant repository with reproduction steps and environment details. |
| **Send a pull request** | Focused fixes, tests, and documentation improvements are welcome. |
| **Report a vulnerability privately** | Follow the project's `SECURITY.md` when available. Do not post exploit details in public issues. |

## Support independent development

All Pharos projects are free to use, open source, and free of advertising. If they help you keep control of your devices, files, or infrastructure, you can support ongoing maintenance, releases, and security work on Lava.top:

<div align="center">

<a href="https://app.lava.top/pharosteam"><img src="https://img.shields.io/badge/Support_Team_Pharos_on-Lava.top-ffd978?style=for-the-badge&labelColor=14224a" alt="Support Team Pharos on Lava.top"></a>

<br>
<sub>Thank you for helping keep these projects public and independent.</sub>

</div>

<br>

<div align="center">

<sub>Pharos Suite (GPL-3.0-or-later + §7(b)) &nbsp;·&nbsp; land.inc (GPL-3.0-or-later + §7(b)) &nbsp;·&nbsp; Velafall Panel (MIT) &nbsp;·&nbsp; Arca (AGPL-3.0-only) &nbsp;·&nbsp; MPEI.Hub (MIT) &nbsp;·&nbsp; <b>Pharos Team</b></sub>

</div>

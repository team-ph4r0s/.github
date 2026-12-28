<div align="center">

<img src="https://raw.githubusercontent.com/team-ph4r0s/.github/main/profile/banner.svg" alt="Team Pharos" width="100%">

<br>

<h1>Team Pharos</h1>

<p>
  <strong>English</strong>
  &nbsp;/&nbsp;
  <a href="https://github.com/team-ph4r0s/.github/blob/main/profile/README.ru.md">Русский</a>
</p>

<p>
  Independent open-source software for privacy, document safety, and local-first tools.<br>
  Everything we ship is free, inspectable, ad-free, and built without hidden telemetry.
</p>

<p>
  <a href="https://github.com/team-ph4r0s/arca/releases/latest"><img src="https://img.shields.io/badge/Arca-v1.0.0-0B6B63?style=flat-square" alt="Arca v1.0.0"></a>
  <a href="https://github.com/team-ph4r0s/PharosSuite/releases/latest"><img src="https://img.shields.io/badge/Pharos_Suite-v2.1.0-1D5BD6?style=flat-square" alt="Pharos Suite v2.1.0"></a>
  <a href="https://github.com/team-ph4r0s/mpei-next/releases/latest"><img src="https://img.shields.io/badge/MPEI.Hub-v1.2.0-14224a?style=flat-square" alt="MPEI.Hub v1.2.0"></a>
  <a href="https://app.lava.top/pharosteam"><img src="https://img.shields.io/badge/Support-Lava.top-ffd978?style=flat-square&labelColor=14224a" alt="Support on Lava.top"></a>
</p>

</div>

## Principles

Named after the Lighthouse of Alexandria, Pharos builds practical software for people who want control over their own files, devices, and communication.

- **Open source by conviction** — code, build scripts, reproducible checks, and threat models stay public.
- **Zero trust** — untrusted documents, attachments, and remote endpoints are isolated before anything is shown.
- **Local-first** — data, keys, and processing remain on hardware you own.
- **No telemetry, no ads** — zero ad SDKs, tracking pixels, or silent background reporting.

The index below lists **public repositories only**.

## Public projects

| Project | Summary | Stack | Version | License |
|:--|:--|:--|:--:|:--:|
| [**Arca**](https://github.com/team-ph4r0s/arca) | Offline document and MMS inspector/viewer inside a disposable Rust/WebAssembly sandbox (`ABI 10`, 0 OS permissions). | Android · iOS · Rust · Wasm | `v1.0.0` | AGPL-3.0-only (+ §7) |
| [**Pharos Suite**](https://github.com/team-ph4r0s/PharosSuite) | Seven standalone offline-first Android workspace apps with optional client-side E2EE sync and Arca handoff. | Android · Kotlin · Gradle | `v2.1.0` | GPL-3.0-or-later (+ §7(b)) |
| [**MPEI.Hub**](https://github.com/team-ph4r0s/mpei-next) | Privacy-first companion app for NRU MPEI students and faculty: offline schedule, campus map, BARS with 2FA. | Android · iOS · KMP | `v1.2.0` | MIT |
| [**land.inc**](https://github.com/team-ph4r0s/land.inc) | Local 2.5D studio for observing and orchestrating 6 official AI coding CLIs with approval gates. | Windows · macOS · Linux · Node.js | `v2.0.0` | GPL-3.0-or-later (+ §7(b)) |
| [**Velafall Panel**](https://github.com/ghostoftheeleven/velafall-panel) | Self-hosted Linux and Windows server panel with SSH, optional agent, and plugin catalog. | Linux · Windows · Node.js · React | `v0.3.64` | MIT |

---

## 1. [Arca](https://github.com/team-ph4r0s/arca)

Offline document and SMS/MMS attachment inspector and viewer whose parsers and core are written in Safe Rust (`#![forbid(unsafe_code)]`) and a disposable `wasmi 2.0.6` WebAssembly sandbox with zero imports. The Android app uses zero Gradle, zero AndroidX, zero third-party Java dependencies, and requests zero OS permissions (no `INTERNET`).

| Home & local stats | Threat X-Ray (DOCM) | Slide preview (PPTX) | Built-in self-test (8/8) |
|:---:|:---:|:---:|:---:|
| <img src="https://raw.githubusercontent.com/team-ph4r0s/arca/main/docs/assets/home-en.png" width="180" alt="Arca home screen"> | <img src="https://raw.githubusercontent.com/team-ph4r0s/arca/main/docs/assets/xray-en.png" width="180" alt="Arca Threat X-Ray"> | <img src="https://raw.githubusercontent.com/team-ph4r0s/arca/main/docs/assets/preview-en.png" width="180" alt="Arca PPTX slide preview"> | <img src="https://raw.githubusercontent.com/team-ph4r0s/arca/main/docs/assets/diagnostics-en.png" width="180" alt="Arca 8-step diagnostics"> |

- **40+ formats:** PDF, OOXML and macro formats, ODF, OLE2, Visio, Access, RTF, EML, SVG/WebP/TIFF/JPEG/PNG, plus SMS/MMS attachments (`SMIL`, `vCard`, `iCalendar`, `ISOBMFF`, `AMR`, `WAV`, `OGG`, `MP3`, `Matroska`/`WebM`, `WAP MMS PDU`).
- **Protection by default:** macros and scripts never execute; `FLAG_SECURE` is on by default; sterile copy export strips active parts and EXIF/GPS metadata and re-scans the result.
- **Honest verdicts & diagnostics:** `Clean` is shown only when all bytes are recognized; the built-in 8-step self-test verifies guest integrity, isolation, and memory cleanup right on the device.
- **Reproducible builds & platforms:** bit-for-bit reproducible unsigned Android packages checked in CI; Android (GitHub Releases, RuStore, F-Droid recipe) and iOS (`app/` with `ShareExtension` and `PrivacyInfo.xcprivacy`).
- **Local stats only:** aggregate Passport counters are on by default on the device with no dates, filenames, or history, and wipe immediately when turned off or reset.

Links: [Repository](https://github.com/team-ph4r0s/arca) · [Latest release](https://github.com/team-ph4r0s/arca/releases/latest) · [Architecture](https://github.com/team-ph4r0s/arca/blob/main/docs/ARCHITECTURE.md) · [Threat model](https://github.com/team-ph4r0s/arca/blob/main/docs/SECURITY_THREAT_MODEL.md) · [Privacy](https://github.com/team-ph4r0s/arca/blob/main/docs/PRIVACY.md) · [PharosSuite integration](https://github.com/team-ph4r0s/arca/blob/main/docs/PHAROS_SUITE_INTEGRATION.md)

---

## 2. [Pharos Suite](https://github.com/team-ph4r0s/PharosSuite)

Seven standalone, offline-first Android workspace apps sharing core modules, zero telemetry, no Google Play Services, and opt-in client-side E2EE sync. Attachments and MMS media integrate directly with **Arca** via explicit certificate-pinned `content://` handoff.

<table>
<tr>
<td align="center" width="14.28%" valign="top">
  <a href="https://github.com/team-ph4r0s/PharosContacts"><img src="https://raw.githubusercontent.com/team-ph4r0s/PharosSuite/main/docs/assets/icons/contacts.png" alt="PharosContacts" width="52" height="52"><br><strong>Contacts</strong></a><br>
  <sub>Address book, dedupe, vCard, QR.</sub>
</td>
<td align="center" width="14.28%" valign="top">
  <a href="https://github.com/team-ph4r0s/PharosDialer"><img src="https://raw.githubusercontent.com/team-ph4r0s/PharosSuite/main/docs/assets/icons/dialer.png" alt="PharosDialer" width="52" height="52"><br><strong>Dialer</strong></a><br>
  <sub>RU/EN T9, screening, blocklist.</sub>
</td>
<td align="center" width="14.28%" valign="top">
  <a href="https://github.com/team-ph4r0s/PharosMessages"><img src="https://raw.githubusercontent.com/team-ph4r0s/PharosSuite/main/docs/assets/icons/messages.png" alt="PharosMessages" width="52" height="52"><br><strong>Messages</strong></a><br>
  <sub>Offline SMS/MMS with Arca inspection.</sub>
</td>
<td align="center" width="14.28%" valign="top">
  <a href="https://github.com/team-ph4r0s/PharosCalendar"><img src="https://raw.githubusercontent.com/team-ph4r0s/PharosSuite/main/docs/assets/icons/calendar.png" alt="PharosCalendar" width="52" height="52"><br><strong>Calendar</strong></a><br>
  <sub>RFC 5545 (.ics), widgets, E2EE.</sub>
</td>
<td align="center" width="14.28%" valign="top">
  <a href="https://github.com/team-ph4r0s/PharosNotes"><img src="https://raw.githubusercontent.com/team-ph4r0s/PharosSuite/main/docs/assets/icons/notes.png" alt="PharosNotes" width="52" height="52"><br><strong>Notes</strong></a><br>
  <sub>Markdown, FTS4, wikilinks, locks.</sub>
</td>
<td align="center" width="14.28%" valign="top">
  <a href="https://github.com/team-ph4r0s/PharosClock"><img src="https://raw.githubusercontent.com/team-ph4r0s/PharosSuite/main/docs/assets/icons/clock.png" alt="PharosClock" width="52" height="52"><br><strong>Clock</strong></a><br>
  <sub>Alarms, challenges, timers, stopwatch.</sub>
</td>
<td align="center" width="14.28%" valign="top">
  <a href="https://github.com/team-ph4r0s/PharosFiles"><img src="https://raw.githubusercontent.com/team-ph4r0s/PharosSuite/main/docs/assets/icons/files.png" alt="PharosFiles" width="52" height="52"><br><strong>Files</strong></a><br>
  <sub>Multi-tab manager, archives, checksums.</sub>
</td>
</tr>
</table>

Links: [Umbrella repository](https://github.com/team-ph4r0s/PharosSuite) · [Latest release (`v2.1.0`)](https://github.com/team-ph4r0s/PharosSuite/releases/latest)

---

## 3. [MPEI.Hub](https://github.com/team-ph4r0s/mpei-next)

Privacy-first companion app for NRU MPEI students and faculty built with Kotlin and Compose Multiplatform for Android 8.0+ and iOS 15.0+, based on MpeiX.

- Offline-cached schedule from the official MPEI API with change alerts.
- BARS account access with TOTP, messenger, and email 2FA flows.
- Offline campus map without Google Play Services or external API keys.
- Zero Firebase, advertising SDKs, analytics, or crash telemetry.

Links: [Repository](https://github.com/team-ph4r0s/mpei-next) · [Latest release (`v1.2.0`)](https://github.com/team-ph4r0s/mpei-next/releases/latest) · [English README](https://github.com/team-ph4r0s/mpei-next/blob/main/README.en.md)

---

## 4. [land.inc](https://github.com/team-ph4r0s/land.inc)

Local 2.5D studio for official AI coding CLIs (Claude Code, Codex, Antigravity, Gemini CLI, Devin CLI, Ollama) with cross-AI orchestration, approval gates, and live local quota monitoring.

Links: [Repository](https://github.com/team-ph4r0s/land.inc) · [Latest release (`v2.0.0`)](https://github.com/team-ph4r0s/land.inc/releases/latest)

---

## 5. [Velafall Panel](https://github.com/ghostoftheeleven/velafall-panel)

Self-hosted Linux and Windows server management panel with SSH, optional agent, plugin catalog, RBAC, and encrypted backups.

Links: [Repository](https://github.com/ghostoftheeleven/velafall-panel) · [Latest release (`v0.3.64`)](https://github.com/ghostoftheeleven/velafall-panel/releases/latest)

---

## Contributing and security

- **Bug reports and ideas:** open an issue in the matching repository with steps to reproduce and environment details.
- **Security reports:** never publish exploit details in public issues. Follow the repository's `SECURITY.md` and use private GitHub Security Advisories.
- **Pull requests:** focused fixes, tests, and documentation improvements are welcome.

## Support

All Pharos projects are free, open source, and free of advertising. If they are useful to you and you would like to support ongoing maintenance and independent releases, you can do so on [Lava.top](https://app.lava.top/pharosteam).

<div align="center">
<sub>Arca (AGPL-3.0-only) · Pharos Suite (GPL-3.0-or-later + §7(b)) · MPEI.Hub (MIT) · land.inc (GPL-3.0-or-later + §7(b)) · Velafall Panel (MIT) · <b>Team Pharos</b></sub>
</div>

<div align="center">

<img src="https://raw.githubusercontent.com/team-ph4r0s/.github/main/profile/banner.svg" alt="Team Pharos" width="100%">

<br>

<h1>Team Pharos</h1>

<p>
  <a href="https://github.com/team-ph4r0s/.github/blob/main/profile/README.md">English</a>
  &nbsp;/&nbsp;
  <strong>Русский</strong>
</p>

<p>
  Независимые программы с открытым исходным кодом для приватности, безопасности документов и локальной работы.<br>
  Всё бесплатно, проверяемо, без рекламы и без скрытой телеметрии.
</p>

<p>
  <a href="https://github.com/team-ph4r0s/arca/releases/latest"><img src="https://img.shields.io/badge/Arca-v1.0.0-0B6B63?style=flat-square" alt="Arca v1.0.0"></a>
  <a href="https://github.com/team-ph4r0s/PharosSuite/releases/latest"><img src="https://img.shields.io/badge/Pharos_Suite-v2.1.0-1D5BD6?style=flat-square" alt="Pharos Suite v2.1.0"></a>
  <a href="https://github.com/team-ph4r0s/mpei-next/releases/latest"><img src="https://img.shields.io/badge/MPEI.Hub-v1.2.0-14224a?style=flat-square" alt="MPEI.Hub v1.2.0"></a>
  <a href="https://app.lava.top/pharosteam"><img src="https://img.shields.io/badge/%D0%9F%D0%BE%D0%B4%D0%B4%D0%B5%D1%80%D0%B6%D0%B0%D1%82%D1%8C-Lava.top-ffd978?style=flat-square&labelColor=14224a" alt="Поддержать на Lava.top"></a>
</p>

</div>

## Принципы

Название **Pharos** отсылает к Александрийскому маяку. Мы делаем понятные и проверяемые инструменты для людей, которые хотят владеть своими файлами, устройствами и перепиской.

- **Открыто по умолчанию** — исходный код, сценарии сборки, проверки воспроизводимости и модель угроз опубликованы.
- **Нулевое доверие** — входящие документы, вложения и внешние узлы изолируются до показа пользователю.
- **Локальная работа** — данные, ключи и разбор остаются на ваших устройствах.
- **Без телеметрии и рекламы** — никаких рекламных SDK, трекеров и негласной отправки данных.

В списке ниже представлены **только публичные репозитории**.

## Публичные проекты

| Проект | Назначение | Стек | Версия | Лицензия |
|:--|:--|:--|:--:|:--:|
| [**Arca**](https://github.com/team-ph4r0s/arca) | Офлайн-проверка и просмотр документов и MMS в одноразовой песочнице Rust/WebAssembly (`ABI 10`, 0 разрешений ОС). | Android · iOS · Rust · Wasm | `v1.0.0` | AGPL-3.0-only (+ §7) |
| [**Pharos Suite**](https://github.com/team-ph4r0s/PharosSuite) | Семь самостоятельных офлайн-приложений для Android с добровольной E2EE-синхронизацией и передачей файлов в Arca. | Android · Kotlin · Gradle | `v2.1.0` | GPL-3.0-or-later (+ §7(b)) |
| [**MPEI.Hub**](https://github.com/team-ph4r0s/mpei-next) | Приложение для студентов и преподавателей НИУ МЭИ: расписание офлайн, карта корпусов, БАРС с 2FA. | Android · iOS · KMP | `v1.2.0` | MIT |
| [**land.inc**](https://github.com/team-ph4r0s/land.inc) | Локальная 2.5D-студия для 6 официальных ИИ CLI с оркестрацией и подтверждением действий. | Windows · macOS · Linux · Node.js | `v2.0.0` | GPL-3.0-or-later (+ §7(b)) |
| [**Velafall Panel**](https://github.com/ghostoftheeleven/velafall-panel) | Self-hosted панель управления Linux- и Windows-серверами по SSH или через опциональный агент. | Linux · Windows · Node.js · React | `v0.3.64` | MIT |

---

## 1. [Arca](https://github.com/team-ph4r0s/arca)

Офлайн-просмотрщик и проверщик документов и вложений SMS/MMS, чьи парсеры и ядро написаны на Safe Rust (`#![forbid(unsafe_code)]`), с одноразовой песочницей WebAssembly (`wasmi 2.0.6`, 0 импортов). Android-приложение собирается без Gradle, AndroidX и сторонних Java-библиотек и не запрашивает ни одного разрешения ОС (включая `INTERNET`).

| Главная и локальный счётчик | Рентген угроз (DOCM) | Просмотр слайдов (PPTX) | Самопроверка 8 из 8 |
|:---:|:---:|:---:|:---:|
| <img src="https://raw.githubusercontent.com/team-ph4r0s/arca/main/docs/assets/home-ru.png" width="180" alt="Главный экран Arca"> | <img src="https://raw.githubusercontent.com/team-ph4r0s/arca/main/docs/assets/xray-ru.png" width="180" alt="Рентген угроз Arca"> | <img src="https://raw.githubusercontent.com/team-ph4r0s/arca/main/docs/assets/preview-ru.png" width="180" alt="Предпросмотр слайдов PPTX в Arca"> | <img src="https://raw.githubusercontent.com/team-ph4r0s/arca/main/docs/assets/diagnostics-ru.png" width="180" alt="Самопроверка 8 из 8 в Arca"> |

- **40+ форматов:** PDF, OOXML и форматы с макросами, ODF, OLE2, Visio, Access, RTF, EML, SVG/WebP/TIFF/JPEG/PNG, а также вложения SMS/MMS (`SMIL`, `vCard`, `iCalendar`, `ISOBMFF`, `AMR`, `WAV`, `OGG`, `MP3`, `Matroska`/`WebM`, `WAP MMS PDU`).
- **Защита по умолчанию:** макросы и сценарии не выполняются; `FLAG_SECURE` включён по умолчанию; создание стерильной копии удаляет активные части и метаданные EXIF/GPS с повторной проверкой результата.
- **Честные вердикты и диагностика:** `Clean` выдаётся только если распознаны все байты; встроенная самопроверка из 8 шагов проверяет целостность модуля, изоляцию и очистку памяти прямо на телефоне.
- **Воспроизводимость и платформы:** побитово воспроизводимая неподписанная сборка Android проверяется в CI; Android (GitHub Releases, RuStore, рецепт F-Droid) и iOS (`app/` с `ShareExtension` и `PrivacyInfo.xcprivacy`).
- **Только локальные итоги:** счётчик «Паспорта» включён по умолчанию, хранит лишь общие числа без дат, имён файлов и истории и мгновенно стирается при выключении или сбросе.

Ссылки: [Репозиторий](https://github.com/team-ph4r0s/arca) · [Последний релиз](https://github.com/team-ph4r0s/arca/releases/latest) · [Архитектура](https://github.com/team-ph4r0s/arca/blob/main/docs/ARCHITECTURE.md) · [Модель угроз](https://github.com/team-ph4r0s/arca/blob/main/docs/SECURITY_THREAT_MODEL.md) · [Приватность](https://github.com/team-ph4r0s/arca/blob/main/docs/PRIVACY.md) · [Интеграция с PharosSuite](https://github.com/team-ph4r0s/arca/blob/main/docs/PHAROS_SUITE_INTEGRATION.md)

---

## 2. [Pharos Suite](https://github.com/team-ph4r0s/PharosSuite)

Семь отдельных офлайн-приложений для Android с общим ядром, без телеметрии и Google Play Services, с добровольной клиентской E2EE-синхронизацией. Документы и вложения MMS передаются в **Arca** по явному `content://` с проверкой сертификата.

<table>
<tr>
<td align="center" width="14.28%" valign="top">
  <a href="https://github.com/team-ph4r0s/PharosContacts"><img src="https://raw.githubusercontent.com/team-ph4r0s/PharosSuite/main/docs/assets/icons/contacts.png" alt="PharosContacts" width="52" height="52"><br><strong>Contacts</strong></a><br>
  <sub>Контакты, дубли, vCard, QR.</sub>
</td>
<td align="center" width="14.28%" valign="top">
  <a href="https://github.com/team-ph4r0s/PharosDialer"><img src="https://raw.githubusercontent.com/team-ph4r0s/PharosSuite/main/docs/assets/icons/dialer.png" alt="PharosDialer" width="52" height="52"><br><strong>Dialer</strong></a><br>
  <sub>RU/EN T9, фильтрация вызовов.</sub>
</td>
<td align="center" width="14.28%" valign="top">
  <a href="https://github.com/team-ph4r0s/PharosMessages"><img src="https://raw.githubusercontent.com/team-ph4r0s/PharosSuite/main/docs/assets/icons/messages.png" alt="PharosMessages" width="52" height="52"><br><strong>Messages</strong></a><br>
  <sub>Офлайн SMS/MMS и проверка в Arca.</sub>
</td>
<td align="center" width="14.28%" valign="top">
  <a href="https://github.com/team-ph4r0s/PharosCalendar"><img src="https://raw.githubusercontent.com/team-ph4r0s/PharosSuite/main/docs/assets/icons/calendar.png" alt="PharosCalendar" width="52" height="52"><br><strong>Calendar</strong></a><br>
  <sub>RFC 5545 (.ics), виджеты, E2EE.</sub>
</td>
<td align="center" width="14.28%" valign="top">
  <a href="https://github.com/team-ph4r0s/PharosNotes"><img src="https://raw.githubusercontent.com/team-ph4r0s/PharosSuite/main/docs/assets/icons/notes.png" alt="PharosNotes" width="52" height="52"><br><strong>Notes</strong></a><br>
  <sub>Markdown, FTS4, викиссылки.</sub>
</td>
<td align="center" width="14.28%" valign="top">
  <a href="https://github.com/team-ph4r0s/PharosClock"><img src="https://raw.githubusercontent.com/team-ph4r0s/PharosSuite/main/docs/assets/icons/clock.png" alt="PharosClock" width="52" height="52"><br><strong>Clock</strong></a><br>
  <sub>Будильники, таймеры, секундомер.</sub>
</td>
<td align="center" width="14.28%" valign="top">
  <a href="https://github.com/team-ph4r0s/PharosFiles"><img src="https://raw.githubusercontent.com/team-ph4r0s/PharosSuite/main/docs/assets/icons/files.png" alt="PharosFiles" width="52" height="52"><br><strong>Files</strong></a><br>
  <sub>Вкладки, архивы, хеш-суммы.</sub>
</td>
</tr>
</table>

Ссылки: [Зонтичный репозиторий](https://github.com/team-ph4r0s/PharosSuite) · [Последний релиз (`v2.1.0`)](https://github.com/team-ph4r0s/PharosSuite/releases/latest)

---

## 3. [MPEI.Hub](https://github.com/team-ph4r0s/mpei-next)

Приложение для студентов и преподавателей НИУ МЭИ на Kotlin и Compose Multiplatform (Android 8.0+ и iOS 15.0+), основано на MpeiX.

- Расписание из официального API МЭИ с локальным кэшем и уведомлениями об изменениях.
- Вход в БАРС с поддержкой 2FA (TOTP, мессенджеры, почта).
- Офлайн-карта корпусов без Google Play Services и сторонних API-ключей.
- Без Firebase, рекламы, аналитики и телеметрии сбоев.

Ссылки: [Репозиторий](https://github.com/team-ph4r0s/mpei-next) · [Последний релиз (`v1.2.0`)](https://github.com/team-ph4r0s/mpei-next/releases/latest) · [English README](https://github.com/team-ph4r0s/mpei-next/blob/main/README.en.md)

---

## 4. [land.inc](https://github.com/team-ph4r0s/land.inc)

Локальная 2.5D-студия для официальных ИИ CLI (Claude Code, Codex, Antigravity, Gemini CLI, Devin CLI, Ollama) с оркестрацией, подтверждением действий и локальным контролем лимитов.

Ссылки: [Репозиторий](https://github.com/team-ph4r0s/land.inc) · [Последний релиз (`v2.0.0`)](https://github.com/team-ph4r0s/land.inc/releases/latest)

---

## 5. [Velafall Panel](https://github.com/ghostoftheeleven/velafall-panel)

Self-hosted панель управления Linux- и Windows-серверами по SSH или через опциональный агент, с каталогом плагинов, RBAC и шифрованными бэкапами.

Ссылки: [Репозиторий](https://github.com/ghostoftheeleven/velafall-panel) · [Последний релиз (`v0.3.64`)](https://github.com/ghostoftheeleven/velafall-panel/releases/latest)

---

## Участие и безопасность

- **Ошибки и предложения:** открывайте Issue в нужном репозитории с шагами воспроизведения и версией ОС.
- **Уязвимости:** не публикуйте детали в открытых Issues — используйте `SECURITY.md` и приватный раздел GitHub Security Advisories.
- **Пул-реквесты:** приветствуются точечные исправления, тесты и документация.

## Поддержка

Все проекты Pharos бесплатны, открыты и свободны от рекламы. Если они полезны и вы хотите поддержать разработку и выпуски, это можно сделать на [Lava.top](https://app.lava.top/pharosteam).

<div align="center">
<sub>Arca (AGPL-3.0-only) · Pharos Suite (GPL-3.0-or-later + §7(b)) · MPEI.Hub (MIT) · land.inc (GPL-3.0-or-later + §7(b)) · Velafall Panel (MIT) · <b>Team Pharos</b></sub>
</div>

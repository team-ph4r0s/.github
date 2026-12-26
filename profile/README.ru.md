<div align="center">

<img src="https://raw.githubusercontent.com/team-ph4r0s/.github/main/profile/banner.svg" alt="Team Pharos — открытые инструменты для безопасности, приватности и локального ИИ" width="100%">

<br>

<h1>Team Pharos</h1>

<p>
  <a href="https://github.com/team-ph4r0s/.github/blob/main/profile/README.md">English</a>
  &nbsp;·&nbsp;
  <strong><a href="https://github.com/team-ph4r0s/.github/blob/main/profile/README.ru.md">Русский</a></strong>
</p>

<p>
  <strong>Открытые инструменты для безопасности, приватности и локального ИИ.</strong><br>
  Прикладное программное обеспечение, инфраструктура и мобильные рабочие пространства,<br>
  которые можно проверить, собрать и запускать под собственным контролем.
</p>

<p>
  <a href="https://github.com/orgs/team-ph4r0s/repositories"><img src="https://img.shields.io/badge/5_%D0%BF%D1%83%D0%B1%D0%BB%D0%B8%D1%87%D0%BD%D1%8B%D1%85_%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%BE%D0%B2-14224a?style=for-the-badge&logo=github&logoColor=ffd978" alt="5 публичных проектов"></a>
  <a href="https://github.com/team-ph4r0s/AtelierContacts"><img src="https://img.shields.io/badge/Pharos_Suite-v1.0.0-1D5BD6?style=for-the-badge&labelColor=14224a" alt="Pharos Suite v1.0.0"></a>
  <a href="https://app.lava.top/pharosteam"><img src="https://img.shields.io/badge/%D0%9F%D0%BE%D0%B4%D0%B4%D0%B5%D1%80%D0%B6%D0%B0%D1%82%D1%8C_%D0%BD%D0%B0-Lava.top-ffd978?style=for-the-badge&labelColor=14224a" alt="Поддержать на Lava.top"></a>
</p>

</div>

---

## Наши принципы

Название **Pharos** отсылает к Александрийскому маяку — ориентиру, который помогает безопасно проходить сложные участки и остаётся видимым издалека. Мы проектируем сфокусированные инструменты с открытым исходным кодом для пользователей и команд, которым важны предсказуемость, прозрачная модель угроз и владение собственными данными.

| Принцип | Что это означает на практике |
|:--|:--|
| **Открыто по умолчанию** | Исходный код, инструкции по сборке, границы песочниц и допущения безопасности доступны для независимой проверки. |
| **Нулевое доверие** | Входящие документы, удалённые узлы и внешние интеграции считаются недоверенными до явной проверки. |
| **Локально и под вашим контролем** | Ключи, конфигурации, журналы и рабочие данные остаются на ваших устройствах и серверах. |
| **Без скрытой телеметрии** | Проекты обходятся без рекламных SDK, трекеров, скрытых облачных зависимостей и негласной отправки данных. |

В витрине ниже представлены **исключительно публичные репозитории** (4 репозитория в организации `team-ph4r0s` и 1 перенесённый проект `ghostoftheeleven/velafall-panel`).

---

## Публичные проекты

| Проект | Назначение | Платформа и стек | Версия | Лицензия |
|:--|:--|:--|:--:|:--:|
| [**Pharos Suite**](https://github.com/team-ph4r0s/AtelierContacts) | Автономный Android-пакет из 6 приложений (контакты, звонилка, календарь, заметки, часы, файлы) с добровольной E2EE-синхронизацией. | Android (API 26–36) · Kotlin · Gradle | `v1.0.0` | GPL-3.0-or-later (+ §7(b)) |
| [**land.inc**](https://github.com/team-ph4r0s/land.inc) | Локальная 2.5D-студия для наблюдения и кросс-ИИ оркестрации 6 провайдеров (Claude Code, Codex, Antigravity, Gemini CLI, Ollama, Devin CLI). | Windows · macOS · Linux · Node.js 24+ · PixiJS | `v2.0.0` | GPL-3.0-or-later (+ §7(b)) |
| [**Velafall Panel**](https://github.com/ghostoftheeleven/velafall-panel) <sub>(бывший Dementia Panel)</sub> | Self-hosted панель управления Linux- и Windows-серверами по SSH или через опциональный агент, с каталогом плагинов SDK v5/v6, RBAC и AES-256-GCM бэкапами. | Linux · Windows · TypeScript · Node.js · React · SQLite | `v0.3.60` | MIT |
| [**Arca**](https://github.com/team-ph4r0s/arca) | Просмотрщик и очиститель недоверенных документов в одноразовой Safe Rust / WebAssembly-песочнице без сети, диска и IPC. | Android · iOS · Rust · WebAssembly | `v0.8.1` | AGPL-3.0-only |
| [**MPEI.Hub**](https://github.com/team-ph4r0s/mpei-next) | Приватный помощник студента и преподавателя НИУ «МЭИ»: офлайн-расписание, БАРС с 2FA и офлайн-карта кампуса. | Android · iOS · Kotlin Multiplatform · Compose | `v0.5.6` | MIT |

---

## 1. [Pharos Suite](https://github.com/team-ph4r0s/AtelierContacts)

**Открытое offline-first рабочее пространство для Android из 6 приложений на общих core-модулях.** Пакет работает без Google Play Services и телеметрии, разделён на сборки `offline` (без разрешений `INTERNET`, `ACCESS_NETWORK_STATE` и `USE_EXACT_ALARM`) и `standard` (добровольная клиентская сквозная синхронизация `PHAR02` на потоковом `AES-256-GCM`, совместимая с `ATEL01`: Google Drive `appDataFolder`, Яндекс Диск, Nextcloud/WebDAV и мост Proton Drive через SAF).

<p>
  <a href="https://github.com/team-ph4r0s/AtelierContacts/releases/tag/v1.0.0"><img src="https://img.shields.io/badge/release-v1.0.0-ffd978?style=flat-square&labelColor=14224a" alt="Pharos Suite v1.0.0"></a>
  <a href="https://github.com/team-ph4r0s/AtelierContacts"><img src="https://img.shields.io/badge/Android-API_26%E2%80%9336-34A853?style=flat-square&logo=android&logoColor=white" alt="Android API 26–36"></a>
  <a href="https://github.com/team-ph4r0s/AtelierContacts"><img src="https://img.shields.io/badge/JDK-17%2B-334155?style=flat-square" alt="JDK 17+"></a>
  <a href="https://github.com/team-ph4r0s/AtelierContacts"><img src="https://img.shields.io/badge/offline_APK-1.95%E2%80%932.44_MB-1D5BD6?style=flat-square" alt="Размер offline APK 1.95–2.44 MB"></a>
  <a href="https://github.com/team-ph4r0s/AtelierContacts/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0--or--later_%2B_%C2%A77(b)-14224a?style=flat-square" alt="GPL-3.0-or-later + §7(b)"></a>
</p>

### Шесть приложений пакета

| Иконка | Приложение | Модуль | Акцент | R8 `offline` APK |
|:--:|:--|:--|:--:|:--:|
| <img src="https://raw.githubusercontent.com/team-ph4r0s/AtelierContacts/main/docs/assets/icons/contacts.png" alt="Иконка PharosContacts" width="44" height="44"> | **PharosContacts** | `:app-contacts` | `COBALT` `#1D5BD6` | 2.44 MB |
| <img src="https://raw.githubusercontent.com/team-ph4r0s/AtelierContacts/main/docs/assets/icons/dialer.png" alt="Иконка PharosDialer" width="44" height="44"> | **PharosDialer** | `:app-dialer` | `EMERALD` `#0B7550` | 2.30 MB |
| <img src="https://raw.githubusercontent.com/team-ph4r0s/AtelierContacts/main/docs/assets/icons/calendar.png" alt="Иконка PharosCalendar" width="44" height="44"> | **PharosCalendar** | `:app-calendar` | `TEAL` `#0B7A8C` | 2.44 MB |
| <img src="https://raw.githubusercontent.com/team-ph4r0s/AtelierContacts/main/docs/assets/icons/notes.png" alt="Иконка PharosNotes" width="44" height="44"> | **PharosNotes** | `:app-notes` | `AMBER` `#9C580C` | 2.30 MB |
| <img src="https://raw.githubusercontent.com/team-ph4r0s/AtelierContacts/main/docs/assets/icons/clock.png" alt="Иконка PharosClock" width="44" height="44"> | **PharosClock** | `:app-clock` | `INDIGO` `#3B4FD8` | 2.13 MB |
| <img src="https://raw.githubusercontent.com/team-ph4r0s/AtelierContacts/main/docs/assets/icons/files.png" alt="Иконка PharosFiles" width="44" height="44"> | **PharosFiles** | `:app-files` | `SLATE` `#334155` | 1.95 MB |

<sub>Общие модули ядра: <code>:core:design</code>, <code>:core:common</code>, <code>:core:crypto</code>, <code>:core:sync</code>, <code>:core:interop</code>.</sub>

### Скриншоты

<table>
<tr>
  <td align="center" width="33%">
    <img src="https://raw.githubusercontent.com/team-ph4r0s/AtelierContacts/main/docs/screenshots/contacts-light.png" alt="PharosContacts — светлая тема" width="100%"><br>
    <sub><b>PharosContacts</b></sub>
  </td>
  <td align="center" width="33%">
    <img src="https://raw.githubusercontent.com/team-ph4r0s/AtelierContacts/main/docs/screenshots/dialer-keypad.png" alt="PharosDialer — экран набора" width="100%"><br>
    <sub><b>PharosDialer</b></sub>
  </td>
  <td align="center" width="33%">
    <img src="https://raw.githubusercontent.com/team-ph4r0s/AtelierContacts/main/docs/screenshots/calendar-month.png" alt="PharosCalendar — вид месяца" width="100%"><br>
    <sub><b>PharosCalendar</b></sub>
  </td>
</tr>
<tr>
  <td align="center" width="33%">
    <img src="https://raw.githubusercontent.com/team-ph4r0s/AtelierContacts/main/docs/screenshots/notes-dark.png" alt="PharosNotes — тёмная тема" width="100%"><br>
    <sub><b>PharosNotes</b></sub>
  </td>
  <td align="center" width="33%">
    <img src="https://raw.githubusercontent.com/team-ph4r0s/AtelierContacts/main/docs/screenshots/clock-alarms.png" alt="PharosClock — будильники" width="100%"><br>
    <sub><b>PharosClock</b></sub>
  </td>
  <td align="center" width="33%">
    <img src="https://raw.githubusercontent.com/team-ph4r0s/AtelierContacts/main/docs/screenshots/files-browse.png" alt="PharosFiles — файловый менеджер" width="100%"><br>
    <sub><b>PharosFiles</b></sub>
  </td>
</tr>
</table>

<div align="center">

[**Репозиторий**](https://github.com/team-ph4r0s/AtelierContacts) &nbsp;·&nbsp;
[**Скачать релиз v1.0.0**](https://github.com/team-ph4r0s/AtelierContacts/releases/latest) &nbsp;·&nbsp;
[Все релизы](https://github.com/team-ph4r0s/AtelierContacts/releases) &nbsp;·&nbsp;
[Лицензия](https://github.com/team-ph4r0s/AtelierContacts/blob/main/LICENSE)

</div>

---

## 2. [land.inc](https://github.com/team-ph4r0s/land.inc)

**Локальная 2.5D-студия для наблюдения и кросс-ИИ оркестрации локальных агентов разработки.** `land.inc` отображает рабочие сессии **6 провайдеров ИИ** в архитектуре «Architectural Drafting Studio» на PixiJS, позволяет собирать многошаговые конвейеры и контролировать квоты без отправки журналов сессий в стороннее облако.

<p>
  <a href="https://github.com/team-ph4r0s/land.inc"><img src="https://img.shields.io/badge/version-v2.0.0-ffd978?style=flat-square&labelColor=14224a" alt="land.inc v2.0.0"></a>
  <a href="https://github.com/team-ph4r0s/land.inc"><img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"></a>
  <a href="https://github.com/team-ph4r0s/land.inc"><img src="https://img.shields.io/badge/Node.js-24%2B-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js 24+"></a>
  <a href="https://github.com/team-ph4r0s/land.inc"><img src="https://img.shields.io/badge/PixiJS-v8-E72264?style=flat-square&logo=pixijs&logoColor=white" alt="PixiJS v8"></a>
  <a href="https://github.com/team-ph4r0s/land.inc"><img src="https://img.shields.io/badge/license-GPL--3.0--or--later_%2B_%C2%A77(b)-14224a?style=flat-square" alt="GPL-3.0-or-later + §7(b)"></a>
</p>

<p>
  <sub><b>6 поддерживаемых провайдеров из коробки:</b> Claude Code &nbsp;·&nbsp; Codex &nbsp;·&nbsp; Antigravity &nbsp;·&nbsp; Gemini CLI &nbsp;·&nbsp; Ollama (локальный HTTP) &nbsp;·&nbsp; Devin CLI (SWE-2.1)</sub>
</p>

<table>
<tr>
<td width="50%" valign="top">

**2.5D-студия на PixiJS**<br>
<sub>Темы <i>Mineral Studio</i> (светлая) и <i>Night Drafting</i> (тёмная), три вида сцены (Офис, Квартал, Сад) и резервный режим без WebGL.</sub>

**Кросс-ИИ оркестрация**<br>
<sub>Пять режимов работы: <code>orchestrator</code>, <code>sequential</code>, <code>critic-loop</code>, <code>council</code>, <code>manager</code>. Конструктор конвейера открывается <b>пустым по умолчанию</b>; есть необязательный шаблон связки Gemini и Devin SWE-2.1 Max с обязательной паузой перед записью файлов.</sub>

**Живые лимиты (клавиша `L`)**<br>
<sub>Пассивная сводка квотных окон из официальных CLI, локальные часовые и суточные счётчики, статус cooldown и мягкие бюджеты на каждого провайдера.</sub>

</td>
<td width="50%" valign="top">

**Анти-бан правила**<br>
<sub>Работа исключительно через официальные локальные CLI (или локальный HTTP Ollama) без извлечения и проксирования OAuth-токенов. В безопасном профиле — не более 1 активной задачи на провайдера с паузой и джиттером ±15%, мгновенная остановка и cooldown при <code>429</code>, ручное подтверждение перед правками файлов.</sub>

**Локальная архитектура и безопасность**<br>
<sub>Демон слушает только <code>127.0.0.1</code> с проверкой same-origin токена (<code>POST /api/token</code> + <code>Sec-WebSocket-Protocol</code>). Состояние хранится в <code>LAND_HOME</code> (<code>~/.land</code>) атомарными JSON-записями с правами <code>0o600</code>. Встроены MCP-инструменты: <code>markitdown</code>, <code>context-budget</code>, <code>strategic-compact</code>, <code>agentic-shield</code>.</sub>

**Кроссплатформенный запуск**<br>
<sub>Монорепозиторий (<code>apps/daemon</code>, <code>apps/office</code>, <code>packages/protocol</code>) со сценариями старта для Windows, macOS и Linux.</sub>

</td>
</tr>
</table>

<div align="center">

[**Репозиторий**](https://github.com/team-ph4r0s/land.inc) &nbsp;·&nbsp;
[Быстрый старт](https://github.com/team-ph4r0s/land.inc#быстрый-старт) &nbsp;·&nbsp;
[Changelog](https://github.com/team-ph4r0s/land.inc/blob/main/CHANGELOG.md) &nbsp;·&nbsp;
[Лицензия](https://github.com/team-ph4r0s/land.inc/blob/main/LICENSE) &nbsp;·&nbsp;
[Notice](https://github.com/team-ph4r0s/land.inc/blob/main/NOTICE) &nbsp;·&nbsp;
[Релизы](https://github.com/team-ph4r0s/land.inc/releases)

</div>

---

## 3. [Velafall Panel](https://github.com/ghostoftheeleven/velafall-panel) <sub>(бывший Dementia Panel)</sub>

**Self-hosted панель управления Linux- и Windows-серверами (бывший Dementia Panel).** Работает без обязательного агента по SSH либо через опциональный [`velafall-agent`](https://github.com/ghostoftheeleven/velafall-agent) (метрики по HTTPS и opt-in задачи по WSS на Linux и Windows). Перенос с адреса `team-ph4r0s/dementia-panel` настроен через HTTP 301 с автоматической миграцией данных с версии `v0.3.39`.

<p>
  <a href="https://github.com/ghostoftheeleven/velafall-panel/releases/tag/v0.3.60"><img src="https://img.shields.io/badge/release-v0.3.60-ffd978?style=flat-square&labelColor=14224a" alt="Velafall Panel v0.3.60"></a>
  <a href="https://github.com/ghostoftheeleven/velafall-panel"><img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"></a>
  <a href="https://github.com/ghostoftheeleven/velafall-panel"><img src="https://img.shields.io/badge/Node.js-%E2%89%A522.13-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js 22.13+"></a>
  <a href="https://github.com/ghostoftheeleven/velafall-panel"><img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React"></a>
  <a href="https://github.com/ghostoftheeleven/velafall-panel"><img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite"></a>
  <a href="https://github.com/ghostoftheeleven/velafall-panel"><img src="https://img.shields.io/badge/license-MIT-14224a?style=flat-square" alt="MIT"></a>
</p>

<table>
<tr>
<td width="50%" valign="top">

**SSH и опциональный агент**<br>
<sub>Поддержка Ubuntu, Debian и AlmaLinux (<code>x86_64</code>; ARM64 для узлов VLESS Reality и мостов), а также Windows 10/11 и Server 2016+ через WinSW.</sub>

**Каталог плагинов SDK v5/v6**<br>
<sub>Официальный каталог <a href="https://github.com/ghostoftheeleven/velafall-plugins"><code>velafall-plugins</code></a>: AmneziaWG, VLESS Reality, мини-SIEM «Сирена», Caddy Manager, AdGuard Home, Stalwart Mail, Midnight Protocol, RustDesk Server и Docker-сервисы.</sub>

</td>
<td width="50%" valign="top">

**RBAC и защита доступа**<br>
<sub>Ролевая модель (Администратор, Оператор, Гость), API-ключи с ограниченными правами (scopes), двухфакторная аутентификация TOTP 2FA, мониторинг узлов и Uptime-проверки.</sub>

**Шифрованные резервные копии**<br>
<sub>Автоматические бэкапы с шифрованием <code>AES-256-GCM</code> и хранением на Яндекс Диске, Google Drive, WebDAV, S3 или локально.</sub>

</td>
</tr>
</table>

<div align="center">

[**Репозиторий**](https://github.com/ghostoftheeleven/velafall-panel) &nbsp;·&nbsp;
[`velafall-agent`](https://github.com/ghostoftheeleven/velafall-agent) &nbsp;·&nbsp;
[`velafall-plugins`](https://github.com/ghostoftheeleven/velafall-plugins) &nbsp;·&nbsp;
[Плагины](https://github.com/ghostoftheeleven/velafall-panel/blob/main/docs/plugins.md) &nbsp;·&nbsp;
[Безопасность](https://github.com/ghostoftheeleven/velafall-panel/blob/main/docs/security.md) &nbsp;·&nbsp;
[Бэкапы](https://github.com/ghostoftheeleven/velafall-panel/blob/main/docs/backups.md) &nbsp;·&nbsp;
[Миграция](https://github.com/ghostoftheeleven/velafall-panel/blob/main/docs/migration.md) &nbsp;·&nbsp;
[Релизы](https://github.com/ghostoftheeleven/velafall-panel/releases)

</div>

---

## 4. [Arca](https://github.com/team-ph4r0s/arca)

**Zero-trust просмотрщик и очиститель недоверенных документов.** Arca разбирает файлы Office, OpenDocument, PDF, RTF, Outlook, Visio, Access и изображения в одноразовой Safe Rust / `wasmi` WebAssembly-песочнице без доступа к сети, диску, часам и IPC, подробно объясняет обнаруженные угрозы и создаёт стерильные копии с нулевой телеметрией.

<p>
  <a href="https://github.com/team-ph4r0s/arca/releases/tag/v0.8.1"><img src="https://img.shields.io/badge/release-v0.8.1-ffd978?style=flat-square&labelColor=14224a" alt="Arca v0.8.1"></a>
  <a href="https://github.com/team-ph4r0s/arca"><img src="https://img.shields.io/badge/Safe_Rust-1.97-000000?style=flat-square&logo=rust&logoColor=white" alt="Safe Rust 1.97"></a>
  <a href="https://github.com/team-ph4r0s/arca"><img src="https://img.shields.io/badge/WebAssembly-wasmi_ABI_v9-654FF0?style=flat-square&logo=webassembly&logoColor=white" alt="WebAssembly wasmi"></a>
  <a href="https://github.com/team-ph4r0s/arca/blob/main/docs/ANDROID.md"><img src="https://img.shields.io/badge/Android-8%E2%80%9316-34A853?style=flat-square&logo=android&logoColor=white" alt="Android 8–16"></a>
  <a href="https://github.com/team-ph4r0s/arca/blob/main/app/README.md"><img src="https://img.shields.io/badge/iOS-16%2B-000000?style=flat-square&logo=apple&logoColor=white" alt="iOS 16+"></a>
  <a href="https://github.com/team-ph4r0s/arca/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-AGPL--3.0--only-14224a?style=flat-square" alt="AGPL-3.0-only"></a>
</p>

<table>
<tr>
<td width="50%" valign="top">

**Безопасная память**<br>
<sub>Ядро парсера написано на Rust (Edition 2024) с директивой <code>#![forbid(unsafe_code)]</code> и жёсткими лимитами ресурсов.</sub>

**Анализ угроз**<br>
<sub>Выявляет макросы, скрипты, внешние шаблоны, трекинг-пиксели, опасные URI-схемы, скрытое содержимое и криминалистические метаданные.</sub>

</td>
<td width="50%" valign="top">

**Одноразовая песочница**<br>
<sub>Wasm-гость изолирован от импортов, сети, файловой системы, часов и IPC; после завершения разбора его память очищается.</sub>

**Стерильные копии**<br>
<sub>Удаляет активное содержимое и метаданные, перерисовывает растровые изображения в новые PNG и выполняет повторную проверку результата.</sub>

</td>
</tr>
</table>

> **Честные вердикты:** статус `Clean` выставляется только после распознавания каждого байта файла. Любые неоднозначные структуры остаются `Unverified`.

<div align="center">

[**Репозиторий**](https://github.com/team-ph4r0s/arca) &nbsp;·&nbsp;
[**Скачать APK**](https://github.com/team-ph4r0s/arca/releases/latest) &nbsp;·&nbsp;
[Архитектура](https://github.com/team-ph4r0s/arca/blob/main/docs/ARCHITECTURE.md) &nbsp;·&nbsp;
[Модель угроз](https://github.com/team-ph4r0s/arca/blob/main/docs/SECURITY_THREAT_MODEL.md) &nbsp;·&nbsp;
[Полигон атак](https://github.com/team-ph4r0s/arca/blob/main/tests/malware-test/README.md) &nbsp;·&nbsp;
[iOS](https://github.com/team-ph4r0s/arca/blob/main/app/README.md) &nbsp;·&nbsp;
[Релизы](https://github.com/team-ph4r0s/arca/releases)

</div>

---

## 5. [MPEI.Hub](https://github.com/team-ph4r0s/mpei-next)

**Открытый помощник студента и преподавателя НИУ «МЭИ» с приоритетом приватности** (на базе MpeiX, Copyright (c) 2021 Anton Kolomeytsev / @tonykolomeytsev). Объединяет офлайн-расписание из официального API МЭИ, доступ к личному кабинету БАРС с двухфакторной аутентификацией и офлайн-карту кампуса на OpenStreetMap без рекламных SDK и трекинга.

<p>
  <a href="https://github.com/team-ph4r0s/mpei-next/releases/tag/v0.5.6"><img src="https://img.shields.io/badge/release-v0.5.6-ffd978?style=flat-square&labelColor=14224a" alt="MPEI.Hub v0.5.6"></a>
  <a href="https://github.com/team-ph4r0s/mpei-next"><img src="https://img.shields.io/badge/Kotlin-Multiplatform-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin Multiplatform"></a>
  <a href="https://github.com/team-ph4r0s/mpei-next"><img src="https://img.shields.io/badge/Compose-Material_3-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white" alt="Compose Material 3"></a>
  <a href="https://github.com/team-ph4r0s/mpei-next"><img src="https://img.shields.io/badge/Android-8.0%2B-34A853?style=flat-square&logo=android&logoColor=white" alt="Android 8.0+"></a>
  <a href="https://github.com/team-ph4r0s/mpei-next/blob/main/docs/IOS.md"><img src="https://img.shields.io/badge/iOS-15.0%2B-000000?style=flat-square&logo=apple&logoColor=white" alt="iOS 15.0+"></a>
  <a href="https://github.com/team-ph4r0s/mpei-next/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-14224a?style=flat-square" alt="MIT"></a>
</p>

- **Офлайн-расписание без прокси** — работает напрямую с официальным API МЭИ, кэширует данные локально и уведомляет об изменениях.
- **БАРС с 2FA** — поддерживает TOTP-аутентификаторы, а также сценарии подтверждения через мессенджеры и электронную почту.
- **Офлайн-карта кампуса** — навигация на базе OpenStreetMap без Google Play Services и сторонних API-ключей.
- **Адаптивный интерфейс** — Material 3, тёмные темы, работа на смартфонах, планшетах и складных устройствах.
- **Нулевой трекинг** — без Firebase, аналитики, рекламных SDK и телеметрии сбоев.

<sub>Примечание: на ветке <code>main</code> версия приложения уже обновлена до <code>1.0.0</code>; последний опубликованный релизный тег на GitHub — <code>v0.5.6</code>.</sub>

<div align="center">

[**Репозиторий**](https://github.com/team-ph4r0s/mpei-next) &nbsp;·&nbsp;
[**Скачать APK**](https://github.com/team-ph4r0s/mpei-next/releases/latest) &nbsp;·&nbsp;
[English README](https://github.com/team-ph4r0s/mpei-next/blob/main/README.en.md) &nbsp;·&nbsp;
[Документация](https://github.com/team-ph4r0s/mpei-next/tree/main/docs) &nbsp;·&nbsp;
[Релизы](https://github.com/team-ph4r0s/mpei-next/releases)

</div>

---

## Как помочь проекту и безопасность

| Действие | Как принять участие |
|:--|:--|
| **Поддержать репозиторий** | Поставьте звезду нужному проекту, чтобы его проще было находить другим пользователям. |
| **Сообщить об ошибке** | Откройте issue в соответствующем репозитории с шагами воспроизведения и версией среды. |
| **Отправить pull request** | Приветствуются исправления, тесты, улучшения безопасности и правки документации. |
| **Сообщить об уязвимости приватно** | Используйте `SECURITY.md` в нужном репозитории; не публикуйте чувствительные детали и PoC в открытых issue. |

---

## Поддержать независимую разработку

Все публичные проекты Team Pharos бесплатны, открыты и не содержат рекламы. Если они экономят вам время или помогают сохранять контроль над данными и инфраструктурой, вы можете поддержать выпуск релизов, инфраструктуру и аудит безопасности:

<div align="center">

<a href="https://app.lava.top/pharosteam"><img src="https://img.shields.io/badge/%D0%9F%D0%BE%D0%B4%D0%B4%D0%B5%D1%80%D0%B6%D0%B0%D1%82%D1%8C_Team_Pharos_%D0%BD%D0%B0-Lava.top-ffd978?style=for-the-badge&labelColor=14224a" alt="Поддержать Team Pharos на Lava.top"></a>

<br>
<sub>Спасибо, что помогаете сохранять проекты открытыми, независимыми и бесплатными.</sub>

</div>

<br>

<div align="center">

<sub>
  <a href="https://github.com/team-ph4r0s/AtelierContacts">Pharos Suite</a> — GPL-3.0-or-later (+ §7(b)) &nbsp;·&nbsp;
  <a href="https://github.com/team-ph4r0s/land.inc">land.inc</a> — GPL-3.0-or-later (+ §7(b)) &nbsp;·&nbsp;
  <a href="https://github.com/ghostoftheeleven/velafall-panel">Velafall Panel</a> — MIT &nbsp;·&nbsp;
  <a href="https://github.com/team-ph4r0s/arca">Arca</a> — AGPL-3.0-only &nbsp;·&nbsp;
  <a href="https://github.com/team-ph4r0s/mpei-next">MPEI.Hub</a> — MIT
  <br>
  <b>Team Pharos</b>
</sub>

</div>

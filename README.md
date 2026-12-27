# Defilade - Mod Menu "HQ Console" v1.0.2 [EN / RU] + Free .CT Tables

[Русский ↓](#user-content-ru)

![Defilade HQ Console Mod Menu Cover](docs/screenshots/cover_wide_en.png)

Bilingual (`EN / RU`) in-game mod menu **"HQ Console"** for **Defilade** (`Early Access v0.1.277`, Steam build `27690032`), plus free Day-0 standalone **Cheat Engine `.CT` tables (`EN` + `RU`, v1.0.2)** for offline Single-Player / Skirmish AI.

Press **`F1`** (or **`F2`**) in battle to open the Defilade-styled tactical console with unit spawner, map drop selector, combat toggles, and camera presets (`80% / 100% / 125%` scaling). Works standalone on the English version or alongside my [Russian localization for Defilade v1.5](https://github.com/neoru-droid/defilade-ru) in any install/uninstall order without external loaders.

- **Game page, EN demo video & updates (EN):** https://neoru-droid.com/en/games/defilade/
- **Страница игры, видео и обновления (RU):** https://neoru-droid.com/games/defilade/
- **Early Access (14 days, then free on GitHub):** https://boosty.to/cd_tixo

## What is inside HQ Console

- **Battlefield Spawner & CRT Radar Drop (36 units):** amber-phosphor isometric drop radar with live sweep, faction selector (`Allies / Enemy / Rebels`), instant search filter, and one-click spawning for infantry squads, armor, helicopters, fortifications, and direct strikes.
- **Combat & Economy Controls:** 16-segment Supply and Manpower LED meters, `+5,000 Supply`, `+200 Men`, `Zero Enemy`, backlit hardware toggles for Infantry God Mode (enemies keep fighting), Vehicle God & Instant Repair, Infinite Ammo & No Jams, Instant Reload, Free Airstrikes / Artillery / Nuke, Reveal Fog of War, No Suppression, Battle Tempo `0x..4x`, and one-click presets (`Defense Line / Full Assault / Sandbox / Alt+0 Reset`).
- **Battlefield Camera:** free zoom and pitch overrides with presets (`Tactical / High Overview / Low Cinematic`) and clean restore.
- **Safety:** 100% offline, automatic lock in multiplayer / PvP matches, clean `Alt+0` rollback, and Steam Deck / Linux support (`install-steamdeck.sh`).

## Screenshots

| Combat & Gauges (EN) | Info & Hotkeys (EN) |
| --- | --- |
| ![Combat EN](docs/screenshots/04_pult_combat_en.png) | ![Info EN](docs/screenshots/05_pult_info_en.png) |

| Spawner & Radar Drop (RU) | Camera & Telemetry (RU) |
| --- | --- |
| ![Spawner RU](docs/screenshots/02_pult_spawn_radar_ru.png) | ![Camera RU](docs/screenshots/03_pult_camera_ru.png) |

## Installation

### Free Cheat Engine `.CT` Tables (Available Day 0 in Releases)

1. Download `Defilade_CT_RU_EN_v1.0.2.zip` from [GitHub Releases](https://github.com/neoru-droid/defilade-mod-ru/releases/latest) (contains `Defilade_v1.0.2.CT` and `Defilade_RU_v1.0.2.CT`).
2. Launch Defilade and start a Single-Player RTS Skirmish match (wait for the map to load).
3. Open the `.CT` file in Cheat Engine 7.4+ and enable options (the table automatically locates Defilade's solo simulation process; `Alt+0` resets all options cleanly).

### HQ Console Mod Menu (Windows / Steam Deck)

1. Close the game. If v1.0.1 is installed, remove it with its original installer first. If paired with the Russian translation v1.3, remove v1.3 and install v1.5 before installing v1.0.2.
2. Extract `Defilade-ModMenu-v1.0.2.zip` to a separate folder.
3. On Windows run `Defilade-ModMenu-Install.bat` and click Install. On Steam Deck / Linux run `bash install-steamdeck.sh --install`.
4. Press `F1` (or `F2`) in battle. Use the installer's Uninstall button (or `bash install-steamdeck.sh --uninstall`) to restore vanilla files.

---

<a id="user-content-ru"></a>

# Defilade - Мод-меню «Пульт штаба» v1.0.2 [EN / RU] и бесплатные таблицы .CT

![Обложка мод-меню Defilade](docs/screenshots/cover_wide.png)

Внутриигровое мод-меню **«Пульт штаба»** для **Defilade** (`Early Access v0.1.277`, сборка Steam `27690032`) с интерфейсом `RU / EN`, плюс бесплатные таблицы Cheat Engine (`.CT` RU + EN, v1.0.2) в День 0.

Открывается в бою по **`F1`** (или **`F2`**) в обновлённом интерфейсе в стиле Defilade: выбор подкреплений и точки высадки на карте, управление ресурсами, защитой, боезапасом, скоростью боя и камерой (масштаб `80% / 100% / 125%`). Не требует сторонних загрузчиков и полностью совместимо с моим [русификатором Defilade v1.5](https://github.com/neoru-droid/defilade-ru) - пакеты ставятся и удаляются в любом порядке.

- **Страница игры, демо-видео и обновления:** https://neoru-droid.com/games/defilade/
- **Ранний доступ на Boosty (14 дней, затем бесплатно здесь):** https://boosty.to/cd_tixo
- **Уведомления о фиксах под патчи Steam:** https://t.me/neoru_droid

## Что внутри «Пульта штаба»

- **Тактический спавнер и ЭЛТ-радар сброса (36 юнитов):** фосфорный ромбовидный радар с живой развёрткой для выбора точки высадки, выбор стороны (`Свои / Враги / Повстанцы`), быстрый поиск и вызов пехоты, бронетехники, вертолётов, укреплений и прямых ударов.
- **Боевой пульт и экономика:** 16-сегментные LED-шкалы снабжения и бойцов, `+5 000 снабж.`, `+200 бойцов`, `Обнулить врага`, авиационные тумблеры (бессмертие пехоты и техники с ремонтом, бесконечный БК без клинов, мгновенная перезарядка, бесплатные авиаудары / арта / ЯО, снятие тумана войны, нет подавления), темп боя `0x..4x` и пресеты (`Оборона рубежа / Полный штурм / Песочница / Сброс Alt+0`).
- **Свободная камера:** настройка зума и наклона с пресетами (`Тактический / Обзор карты / Низкий кино`) и чистый откат.
- **Безопасность:** полный офлайн-режим, автоматическая блокировка функций в сетевых PvP-матчах, чистый откат по `Alt+0` и поддержка Steam Deck (`install-steamdeck.sh`).

## Скриншоты из игры

| Боевой пульт (RU) | Спавнер и радар (RU) |
| --- | --- |
| ![Боевой пульт RU](docs/screenshots/01_pult_combat_ru.png) | ![Спавнер RU](docs/screenshots/02_pult_spawn_radar_ru.png) |

| Камера и телеметрия (RU) | Совместно с русификатором (RU) |
| --- | --- |
| ![Камера RU](docs/screenshots/03_pult_camera_ru.png) | ![Совместно с RU](docs/screenshots/06_pult_coexist_ru.png) |

## Установка

### Бесплатные таблицы Cheat Engine (.CT, доступны сразу)

1. Скачайте `Defilade_CT_RU_EN_v1.0.2.zip` из [GitHub Releases](https://github.com/neoru-droid/defilade-mod-ru/releases/latest) (внутри русская `Defilade_RU_v1.0.2.CT` и английская `Defilade_v1.0.2.CT`).
2. Запустите Defilade и зайдите в одиночную схватку RTS против ИИ (дождитесь загрузки карты).
3. Откройте таблицу в Cheat Engine 7.4+ и включайте нужные строки (таблица сама находит процесс симуляции одиночного боя; `Alt+0` сбрасывает всё).

### Мод-меню «Пульт штаба» (Windows / Steam Deck)

1. Закройте игру. Если установлен пульт 1.0.1, сначала удалите его прежним установщиком. Если стоял перевод 1.3, удалите его и установите перевод 1.5.
2. Распакуйте `Defilade-ModMenu-v1.0.2.zip` в отдельную папку.
3. На Windows запустите `Defilade-ModMenu-Install.bat` и нажмите «Установить». На Steam Deck / Linux выполните `bash install-steamdeck.sh --install`.
4. В бою нажмите `F1` (или `F2`). Для удаления нажмите «Удалить» в установщике или выполните `bash install-steamdeck.sh --uninstall`.

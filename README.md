# Defilade - Mod Menu "HQ Console" v1.0.2 [EN / RU] + Free .CT Tables

[Русский ↓](#user-content-ru)

![Defilade HQ Orders Mod Menu Cover](docs/screenshots/cover_wide_en.png)

Bilingual (`EN / RU`) in-game mod menu **"HQ Console" (HQ orders)** for **Defilade** (`Early Access v0.1.280`, Steam build `27743284`), plus free Day-0 standalone **Cheat Engine `.CT` tables (`EN` + `RU`, v1.0.2)** for offline Single-Player / Skirmish AI.

Press **`F1`** (or **`F2`**, or **`L3 + R3`** on gamepad) in battle to open the compact Defilade-styled tactical panel docked cleanly above the squad orders bar. During early tutorial hints it automatically moves upward to leave room for the instructor and captions. Works standalone on the English version or alongside my [Russian localization for Defilade v1.5.1](https://github.com/neoru-droid/defilade-ru) in any install/uninstall order without external loaders.

- **Game page, demo video & updates (EN):** https://neoru-droid.com/en/games/defilade/
- **Страница игры, видео и обновления (RU):** https://neoru-droid.com/games/defilade/
- **Early Access (14 days, then free on GitHub):** https://boosty.to/cd_tixo

## What is inside HQ Console v1.0.2

- **Combat (`Alt+1..7`):** opens first with 7 hotkeys in one row (`Infantry`, `Vehicles`, `Resolve`, `Ammo`, `Reload`, `Support`, `Vision`), hover and gamepad descriptions, quick grants (`+5,000 Supply`, `+200 Troops`), battle tempo (`Pause`, `1/4x`, `1/2x`, `1x`, `2x`, `4x`), `Heal & repair`, and `Reset` (`Alt+0`).
- **Reinforcements (36 units):** category filters (`All / Infantry / Vehicles / Air / Strikes`), faction selector (`Allies / Enemy / Rebels`), keyboard search by name, and an interactive isometric drop-point map with `Center on Cam`.
- **Camera:** sliders for camera pitch, zoom distance, and scroll speed, presets (`Tactical / Cinema / Overview`), and one-click `Reset`.
- **HQ:** presets (`Defense / Assault / Sandbox`), `Unlimited Supply`, `Unlimited Manpower`, `Clear enemy resources`, `Infantry Speed`, optional toggle persistence (`Remember toggles`, off by default), `Scale 80% / 100% / 125%`, panel placement (`Bottom / Top`), `EN / RU` language switch, help, and links.
- **Safety:** offline single-player only, automatically blocked in multiplayer matches, clean `Alt+0` rollback, and Steam Deck / Linux support (`install-steamdeck.sh`).

## Screenshots

| Combat Orders (EN) | Reinforcements & Drop Map (EN) |
| --- | --- |
| ![Combat EN](docs/screenshots/04_pult_combat_en.png) | ![Reinforcements EN](docs/screenshots/08_pult_spawn_radar_en.png) |

| Camera Controls (EN) | HQ Settings & Language (EN) |
| --- | --- |
| ![Camera EN](docs/screenshots/09_pult_camera_en.png) | ![HQ EN](docs/screenshots/05_pult_info_en.png) |

| Combat Orders in Battle (RU) | Reinforcements & Trench Battle (RU) |
| --- | --- |
| ![Combat RU](docs/screenshots/01_pult_combat_ru.png) | ![Reinforcements RU](docs/screenshots/02_pult_spawn_radar_ru.png) |

| 1280x800 Search Filter (RU) | Free CT Table Lua-UI v1.0.2 (Build 27690032) |
| --- | --- |
| ![Search 1280x800](docs/screenshots/07_pult_deck_1280x800.png) | ![CT v1.0.2](docs/screenshots/10_ct_luaui_v102.png) |

## Installation

### Free Cheat Engine `.CT` Tables (Available Day 0 in Releases)

1. Download `Defilade_CT_RU_EN_v1.0.2.zip` from [GitHub Releases](https://github.com/neoru-droid/defilade-mod-ru/releases/latest) (contains `Defilade_v1.0.2.CT` and `Defilade_RU_v1.0.2.CT`, 13 options for solo skirmish).
2. Launch Defilade and start a Single-Player RTS Skirmish match (wait for the map to load).
3. Open the `.CT` file in Cheat Engine 7.4+ and enable options (the table automatically locates Defilade's solo simulation process; `Alt+0` resets all options cleanly).

### HQ Console Mod Menu (Windows / Steam Deck)

1. Close the game. If v1.0.1 is installed, remove it with its original installer first. If paired with the Russian translation v1.3, remove v1.3 and install v1.5.1 before installing v1.0.2.
2. Extract `Defilade-ModMenu-v1.0.2.zip` to a separate folder.
3. On Windows run `Defilade-ModMenu-Install.bat` and click Install. On Steam Deck / Linux run `bash install-steamdeck.sh --install`.
4. Press `F1` (or `F2`, or `L3 + R3`) in battle. Switch `EN / RU`, panel position, and scale inside the **HQ** tab. Use the installer's Uninstall button (or `bash install-steamdeck.sh --uninstall`) to restore vanilla files.

---

<a id="user-content-ru"></a>

# Defilade - Мод-меню «Пульт штаба» v1.0.2 [EN / RU] и бесплатные таблицы .CT

![Обложка мод-меню Defilade](docs/screenshots/cover_wide.png)

Внутриигровое мод-меню **«Пульт штаба» (Приказы штаба)** для **Defilade** (`Early Access v0.1.280`, сборка Steam `27743284`) с интерфейсом `RU / EN`, плюс бесплатные таблицы Cheat Engine (`.CT` RU + EN, v1.0.2) в День 0.

Открывается в бою по **`F1`** (или **`F2`**, либо **`L3 + R3`** на геймпаде) в обновлённом интерфейсе в стиле Defilade над панелью приказов отряда. Во время первых подсказок обучения панель автоматически поднимается выше, освобождая место для инструктора и реплик. Не требует сторонних загрузчиков и полностью совместимо с моим [русификатором Defilade v1.5.1](https://github.com/neoru-droid/defilade-ru): пакеты ставятся и удаляются в любом порядке.

- **Страница игры, демо-видео и обновления:** https://neoru-droid.com/games/defilade/
- **Ранний доступ на Boosty (14 дней, затем бесплатно здесь):** https://boosty.to/cd_tixo
- **Уведомления о фиксах под патчи Steam:** https://t.me/neoru_droid

## Что внутри «Пульта штаба» v1.0.2

- **Бой (`Alt+1..7`):** открывается первым с 7 командами в один ряд (`Пехота`, `Техника`, `Стойкость`, `Патроны`, `Перезарядка`, `Поддержка`, `Обзор`), описаниями при наведении или выборе на геймпаде, кнопками `+5 000` снабжения и `+200` бойцов, темпом боя (`Пауза`, `1/4x`, `1/2x`, `1x`, `2x`, `4x`), `Лечение и ремонт` и `Сброс` (`Alt+0`).
- **Подкрепления (36 юнитов):** категории (`Все / Пехота / Техника / Авиация / Удары`), выбор стороны (`Свои / Враги / Повстанцы`), поиск по названию с клавиатуры и интерактивная карта выбора точки высадки с кнопкой `В центр камеры`.
- **Камера:** ползунки угла наклона, дистанции обзора и скорости прокрутки, пресеты (`Тактика / Кино / Обзор`) и кнопка `Сброс`.
- **Штаб:** готовые наборы (`Оборона / Штурм / Песочница`), `Снабжение без лимита`, `Бойцы без лимита`, `Обнулить ресурсы врага`, скорость пехоты, опция `Запоминать режимы` (при первом запуске выключена), масштаб `80% / 100% / 125%`, положение панели (`Внизу / Вверху`), переключатель языка `RU / EN`, справка и ссылки.
- **Безопасность:** только одиночный режим, автоматическая блокировка в сетевых матчах, чистый откат по `Alt+0` и поддержка Steam Deck (`install-steamdeck.sh`).

## Скриншоты из игры

| Бой и приказы (RU) | Подкрепления и карта высадки (RU) |
| --- | --- |
| ![Бой RU](docs/screenshots/01_pult_combat_ru.png) | ![Подкрепления RU](docs/screenshots/02_pult_spawn_radar_ru.png) |

| Камера (RU) | Штаб и настройки (RU) |
| --- | --- |
| ![Камера RU](docs/screenshots/03_pult_camera_ru.png) | ![Штаб RU](docs/screenshots/06_pult_coexist_ru.png) |

| Поиск в окне 1280x800 (RU) | Бесплатная таблица CT v1.0.2 (Lua-UI) |
| --- | --- |
| ![Поиск 1280x800](docs/screenshots/07_pult_deck_1280x800.png) | ![CT v1.0.2](docs/screenshots/10_ct_luaui_v102.png) |

## Установка

### Бесплатные таблицы Cheat Engine (.CT, доступны сразу)

1. Скачайте `Defilade_CT_RU_EN_v1.0.2.zip` из [GitHub Releases](https://github.com/neoru-droid/defilade-mod-ru/releases/latest) (внутри русская `Defilade_RU_v1.0.2.CT` и английская `Defilade_v1.0.2.CT`, 13 опций для одиночной схватки).
2. Запустите Defilade и зайдите в одиночную схватку RTS против ИИ (дождитесь загрузки карты).
3. Откройте таблицу в Cheat Engine 7.4+ и включайте нужные строки (таблица сама находит процесс симуляции одиночного боя; `Alt+0` сбрасывает всё).

### Мод-меню «Пульт штаба» (Windows / Steam Deck)

1. Закройте игру. Если установлен пульт 1.0.1, сначала удалите его прежним установщиком. Если стоял перевод 1.3, удалите его и установите перевод 1.5.1.
2. Распакуйте `Defilade-ModMenu-v1.0.2.zip` в отдельную папку.
3. На Windows запустите `Defilade-ModMenu-Install.bat` и нажмите «Установить». На Steam Deck / Linux выполните `bash install-steamdeck.sh --install`.
4. В бою нажмите `F1` (или `F2`, либо `L3 + R3`). Язык `RU / EN`, положение и размер панели меняются во вкладке **«Штаб»**. Для удаления нажмите «Удалить» в установщике или выполните `bash install-steamdeck.sh --uninstall`.

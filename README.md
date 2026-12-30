# Defilade - Mod Menu "HQ Console" v1.0.4 [EN / RU] + Free .CT Tables

[Русский ↓](#user-content-ru)

**[Download HQ Console v1.0.4 & CT v1.0.3](https://github.com/neoru-droid/defilade-mod-ru/releases/latest)** · [All Releases](https://github.com/neoru-droid/defilade-mod-ru/releases)

![Defilade HQ Orders Mod Menu Cover](docs/screenshots/cover_wide_en.png)

Bilingual (`EN / RU`) in-game mod menu **"HQ Console" (HQ orders)** v1.0.4 for **Defilade** (`Early Access v0.1.283`, Steam build `27764010`), plus standalone **Cheat Engine `.CT` tables (`EN` + `RU`, v1.0.3)** for offline Single-Player / Skirmish AI. Both are now free and open in GitHub Releases.

Press **`F1`** (or **`F2`**, or **`L3 + R3`** on gamepad) in battle to open the compact Defilade-styled tactical panel docked cleanly above the squad orders bar. During early tutorial hints it automatically moves upward to leave room for the instructor and captions. Works standalone on the English version or alongside my [Russian localization for Defilade v1.5.3](https://github.com/neoru-droid/defilade-ru) via the shared `winmm.dll` loader in any install/uninstall order without touching original Steam game libraries.

- **Game page, demo video & updates (EN):** https://neoru-droid.com/en/games/defilade/
- **Страница игры, видео и обновления (RU):** https://neoru-droid.com/games/defilade/
- **Boosty (open posts & support):** https://boosty.to/cd_tixo/posts/fa122875-1bca-4738-8b07-ba38e8b44252

## What is new in v1.0.4

- Switched Windows loading to the shared `winmm.dll` proxy: stock Steam game libraries remain untouched, and HQ Console survives Steam file integrity checks.
- Updated Windows installer with a unified tactical layout and automatic migration from v1.0.3 (and pairing with Defilade-RU v1.5.3 in either install/uninstall order).

## What is inside HQ Console v1.0.4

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

| 1280x800 Search Filter (RU) | Free CT Table Lua-UI (Build 27764010) |
| --- | --- |
| ![Search 1280x800](docs/screenshots/07_pult_deck_1280x800.png) | ![CT Lua-UI](docs/screenshots/10_ct_luaui_v102.png) |

## Installation

### HQ Console Mod Menu v1.0.4 (Windows / Steam Deck)

1. Close the game. Version 1.0.4 can be installed directly over v1.0.3 (migrates automatically) and alongside [Defilade-RU v1.5.3](https://github.com/neoru-droid/defilade-ru).
2. Download and extract `Defilade-ModMenu-v1.0.4.zip` from [GitHub Releases](https://github.com/neoru-droid/defilade-mod-ru/releases/latest) to a separate folder.
3. On Windows run `Defilade-ModMenu-Install.bat` and click Install. On Steam Deck / Linux run `bash install-steamdeck.sh --install`.
4. Press `F1` (or `F2`, or `L3 + R3`) in battle. Switch `EN / RU`, panel position, and scale inside the **HQ** tab. Use the installer's Uninstall button (or `bash install-steamdeck.sh --uninstall`) to restore vanilla files.
5. **SHA-256 & VirusTotal (`v0.1.283` / `27764010`):**
   - `Defilade-ModMenu-v1.0.4.zip` (`1,048,852 B`): `ae342dabaf777bb46631c11e19e8c6b238e5facacb3fff0c380709b3b9b341be` ([VT `0/68`](https://www.virustotal.com/gui/file/ae342dabaf777bb46631c11e19e8c6b238e5facacb3fff0c380709b3b9b341be))
   - `winmm.dll` (Windows): `f203f67e278f091e96b4a0771351e55b8c1e135ca07ada07b13c87c346665bc3` ([VT `0/70`](https://www.virustotal.com/gui/file/f203f67e278f091e96b4a0771351e55b8c1e135ca07ada07b13c87c346665bc3))
   - `libsentry.windows.release.x86_64.dll` (Steam Deck): `caf5d2313f3223b369ae8715423fe5a64ac5651fad6fa0eabbcd985073108c41` ([VT `0/67`](https://www.virustotal.com/gui/file/caf5d2313f3223b369ae8715423fe5a64ac5651fad6fa0eabbcd985073108c41))

### Free Cheat Engine `.CT` Tables v1.0.3

1. Download `Defilade_CT_RU_EN_v1.0.3.zip` from [GitHub Releases](https://github.com/neoru-droid/defilade-mod-ru/releases/latest) (contains `Defilade_v1.0.3.CT` and `Defilade_RU_v1.0.3.CT`, 13 options for solo skirmish; standalone `Defilade_LuaUI_v1.0.3.CT` is also available for `v0.1.283` / Steam build `27764010`).
2. Launch Defilade and start a Single-Player RTS Skirmish match (wait for the map to load).
3. Open the `.CT` file in Cheat Engine 7.4+ and enable options (the table automatically locates Defilade's solo simulation process; `Alt+0` resets all options cleanly).
4. **Cheat Engine `.CT` SHA-256 & VirusTotal (`v0.1.283` / `27764010`):**
   - `Defilade_CT_RU_EN_v1.0.3.zip`: `9ef88d26803111cb1ea1bae4a1f236f351fe3f40394db6ecd29c3648fa940557` ([VT `0/64`](https://www.virustotal.com/gui/file/9ef88d26803111cb1ea1bae4a1f236f351fe3f40394db6ecd29c3648fa940557))
   - `Defilade_v1.0.3.CT`: `dae74738a0cbd3414db96ef3b63cf0ce16d0af1c408fd012312d5f8383d81025` ([VT `0/62`](https://www.virustotal.com/gui/file/dae74738a0cbd3414db96ef3b63cf0ce16d0af1c408fd012312d5f8383d81025))
   - `Defilade_RU_v1.0.3.CT`: `df2d63b1c9d74327733318b892d287df4af6632e5c01dd9f3a7857531928e0c9` ([VT `0/62`](https://www.virustotal.com/gui/file/df2d63b1c9d74327733318b892d287df4af6632e5c01dd9f3a7857531928e0c9))
   - `Defilade_LuaUI_v1.0.3.CT`: `d281bcd38d926338fecca2a93c5f89243644b28f524503e4d0924c64cbf0213c` ([VT `0/62`](https://www.virustotal.com/gui/file/d281bcd38d926338fecca2a93c5f89243644b28f524503e4d0924c64cbf0213c))

---

<a id="user-content-ru"></a>

# Defilade - Мод-меню «Пульт штаба» v1.0.4 [EN / RU] и бесплатные таблицы .CT

![Обложка мод-меню Defilade](docs/screenshots/cover_wide.png)

Внутриигровое мод-меню **«Пульт штаба» (Приказы штаба)** v1.0.4 для **Defilade** (`Early Access v0.1.283`, сборка Steam `27764010`) с интерфейсом `RU / EN`, плюс бесплатные таблицы Cheat Engine (`.CT` RU + EN, v1.0.3). Теперь оба пакета открыты бесплатно в GitHub Releases и на Boosty.

Открывается в бою по **`F1`** (или **`F2`**, либо **`L3 + R3`** на геймпаде) в интерфейсе в стиле Defilade над панелью приказов отряда. Во время первых подсказок обучения панель автоматически поднимается выше, освобождая место для инструктора и реплик. Работает через общий `winmm.dll` без замены штатных файлов игры и полностью совместимо с моим [русификатором Defilade v1.5.3](https://github.com/neoru-droid/defilade-ru): пакеты ставятся и удаляются в любом порядке.

- **Страница игры, демо-видео и обновления:** https://neoru-droid.com/games/defilade/
- **Открытый пост «Пульта штаба» на Boosty:** https://boosty.to/cd_tixo/posts/fa122875-1bca-4738-8b07-ba38e8b44252
- **Уведомления о фиксах под патчи Steam:** https://t.me/neoru_droid

## Что нового в 1.0.4

- Загрузчик в Windows переведён на общий `winmm.dll`: штатная библиотека игры остаётся нетронутой, мод-меню сохраняется после проверки файлов Steam.
- Обновлён установщик для Windows с единым оформлением и автоматическим обновлением с версии 1.0.3.

## Что внутри «Пульта штаба» v1.0.4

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

| Поиск в окне 1280x800 (RU) | Бесплатная таблица CT (Lua-UI) |
| --- | --- |
| ![Поиск 1280x800](docs/screenshots/07_pult_deck_1280x800.png) | ![CT Lua-UI](docs/screenshots/10_ct_luaui_v102.png) |

## Установка

### Мод-меню «Пульт штаба» v1.0.4 (Windows / Steam Deck)

1. Закройте игру. Версию 1.0.4 можно ставить поверх версии 1.0.3 (миграция проходит автоматически) и в паре с [переводом 1.5.3](https://github.com/neoru-droid/defilade-ru).
2. Скачайте и распакуйте `Defilade-ModMenu-v1.0.4.zip` из [GitHub Releases](https://github.com/neoru-droid/defilade-mod-ru/releases/latest) в отдельную папку.
3. На Windows запустите `Defilade-ModMenu-Install.bat` и нажмите «Установить». На Steam Deck / Linux выполните `bash install-steamdeck.sh --install`.
4. В бою нажмите `F1` (или `F2`, либо `L3 + R3`). Язык `RU / EN`, положение и размер панели меняются во вкладке **«Штаб»**. Для удаления нажмите «Удалить» в установщике или выполните `bash install-steamdeck.sh --uninstall`.
5. **SHA-256 и VirusTotal (`v0.1.283` / `27764010`):**
   - `Defilade-ModMenu-v1.0.4.zip` (`1,048,852 Б`): `ae342dabaf777bb46631c11e19e8c6b238e5facacb3fff0c380709b3b9b341be` ([VT `0/68`](https://www.virustotal.com/gui/file/ae342dabaf777bb46631c11e19e8c6b238e5facacb3fff0c380709b3b9b341be))
   - `winmm.dll` (Windows): `f203f67e278f091e96b4a0771351e55b8c1e135ca07ada07b13c87c346665bc3` ([VT `0/70`](https://www.virustotal.com/gui/file/f203f67e278f091e96b4a0771351e55b8c1e135ca07ada07b13c87c346665bc3))
   - `libsentry.windows.release.x86_64.dll` (Steam Deck): `caf5d2313f3223b369ae8715423fe5a64ac5651fad6fa0eabbcd985073108c41` ([VT `0/67`](https://www.virustotal.com/gui/file/caf5d2313f3223b369ae8715423fe5a64ac5651fad6fa0eabbcd985073108c41))

### Бесплатные таблицы Cheat Engine (.CT v1.0.3)

1. Скачайте `Defilade_CT_RU_EN_v1.0.3.zip` из [GitHub Releases](https://github.com/neoru-droid/defilade-mod-ru/releases/latest) (внутри русская `Defilade_RU_v1.0.3.CT` и английская `Defilade_v1.0.3.CT`, 13 опций для одиночной схватки; отдельная `Defilade_LuaUI_v1.0.3.CT` также обновлена под `v0.1.283` / `27764010`).
2. Запустите Defilade и зайдите в одиночную схватку RTS против ИИ (дождитесь загрузки карты).
3. Откройте таблицу в Cheat Engine 7.4+ и включайте нужные строки (таблица сама находит процесс симуляции одиночного боя; `Alt+0` сбрасывает всё).
4. **Таблицы `.CT` - SHA-256 и VirusTotal (`v0.1.283` / `27764010`):**
   - `Defilade_CT_RU_EN_v1.0.3.zip`: `9ef88d26803111cb1ea1bae4a1f236f351fe3f40394db6ecd29c3648fa940557` ([VT `0/64`](https://www.virustotal.com/gui/file/9ef88d26803111cb1ea1bae4a1f236f351fe3f40394db6ecd29c3648fa940557))
   - `Defilade_v1.0.3.CT`: `dae74738a0cbd3414db96ef3b63cf0ce16d0af1c408fd012312d5f8383d81025` ([VT `0/62`](https://www.virustotal.com/gui/file/dae74738a0cbd3414db96ef3b63cf0ce16d0af1c408fd012312d5f8383d81025))
   - `Defilade_RU_v1.0.3.CT`: `df2d63b1c9d74327733318b892d287df4af6632e5c01dd9f3a7857531928e0c9` ([VT `0/62`](https://www.virustotal.com/gui/file/df2d63b1c9d74327733318b892d287df4af6632e5c01dd9f3a7857531928e0c9))
   - `Defilade_LuaUI_v1.0.3.CT`: `d281bcd38d926338fecca2a93c5f89243644b28f524503e4d0924c64cbf0213c` ([VT `0/62`](https://www.virustotal.com/gui/file/d281bcd38d926338fecca2a93c5f89243644b28f524503e4d0924c64cbf0213c))

## Скачать
- **[Скачать мод-меню v1.0.4 (ZIP)](https://github.com/neoru-droid/defilade-mod-ru/releases/download/v1.0.4/Defilade-ModMenu-v1.0.3.zip)** · [Таблица .CT и другие файлы на GitHub Releases](https://github.com/neoru-droid/defilade-mod-ru/releases/latest)
- **[Страница игры с видео-демо и установкой](https://neoru-droid.com/games/defilade/)** · **[Пост на Boosty](https://boosty.to/cd_tixo/posts/fa122875-1bca-4738-8b07-ba38e8b44252)**
- **Обновления и поддержка:** обновления под патчи и другие моды выходят на витрине, поддержать разработку можно добровольно на [Boosty](https://boosty.to/cd_tixo)

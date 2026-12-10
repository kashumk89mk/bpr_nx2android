# Burnout Paradise Remastered — Android Native Port (`v2.0.0`)

[![Telegram](https://img.shields.io/badge/Telegram-@lshkports-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/lshkports)

[English](#english) | [Русский](#русский)

---

## English

A fork of [nx2android](https://github.com/shirai91/nx2android) (MIT License) with a custom Android launcher, adaptive touch HUD, and automatic GPU/CPU detection (Snapdragon Adreno / MediaTek Mali) for **Burnout Paradise Remastered** (`0100DBF01000A000`).

> [!IMPORTANT]
> **No game files or decryption keys are included.** You must dump `RomFS` from your own legally owned copy of the game. `prod.keys` does **not** need to be placed on your phone — it is only required once on PC when extracting `RomFS`.

### System Requirements
- **OS:** Android 12+ (`arm64-v8a` / 64-bit only; APK `minSdkVersion` is 29, native `libdmhost.so` is built against NDK API 31).
- **RAM:** 6 GB+ (8 GB+ recommended).
- **GPU:** Vulkan 1.1+ (Adreno 6xx/7xx/8xx or MediaTek Mali with PanVK / System Vulkan).
- **Verified Performance:** **60 FPS** at `720p` max settings on **Snapdragon 870 (Adreno 650)** with clean audio (no crackling).

### Installation (Prebuilt APK from Releases)
1. Download `BPR_v2.0.0_full.apk` from **Releases** (`v2.0.0`) — or `BPR_v2.0.0_patch.apk` if updating an existing installation.
2. Extract `RomFS` from your `.nsp` dump and copy it to your device at:
   `/sdcard/Games/BPR/RomFS`
3. Install the APK, grant storage permission, and launch the game from the launcher.

### What's New in `v2.0.0`
- **Unified Native Core & Performance:** Rebuilt on the optimized NFSHPR v2.1.0 native base (`DM_VK_BDA=1`, `DM_VK_RP=1`, zero-copy buffers & UBOs, `DM_VK_INFLIGHT=2`, `376/376` baked de-Maxwellized SPIR-V shaders, native `20:9` aspect ratio patches). Clean audio (no crackling) and **60 FPS** at `720p` max settings on Snapdragon 870.
- **UI & Texture Fix:** Fixed uncompressed 2D UI texture uploads from CPU pools (`cpu_content_tex`) and bindless texture cache invalidation so title backgrounds, `MAIN MENU` panels, and button prompts render properly.
- **Adaptive Touch Controls:** Automatic HUD switching driven by game FSM state (`BrnGame` / `UiMgr`), hiding touch buttons during intro, menus, and loading screens and enabling driving controls in-game.
- **Launcher & Diagnostics:** Fast launcher with in-app update checker, extended FPS overlay (CPU/GPU ms), Feedback links (GitHub + Telegram), and **Extra Logs** diagnostic mode.

### Hardware Auto-Detection
- **Snapdragon (Adreno 6xx/7xx):** Turnip (`libvulkan_freedreno.so` / `libvulkan.purple.so`), `GMEM ON`.
- **MediaTek (Dimensity / Mali / Immortalis):** Bundled **PanVK 1.4.363** (`libvulkan_panfrost_jm.so` / `libvulkan_panfrost.so`) with automatic fallback to System Vulkan, plus native Mali fixes (`spv_no_clip`, `dualSrcBlend` fallback, `gralloc_extra`).
- **Adreno 8xx / Others:** System Vulkan / Purple.

### Repository Structure
- `nx2android/` — native host & Vulkan backend (HUD, FSR, shader baker, native render optimizations, Mali/PanVK & Turnip support)
- `launcher/` — Android launcher source code (`org.nx2a.bpr.launcher`)
- `LICENSE` — MIT License (`Copyright (c) 2026 seedds`)

### Credits & Acknowledgements
- **Original port author & engine:** [nx2android](https://github.com/shirai91/nx2android) (`seedds`)
- **MediaTek (Mali) renderer:** huge thanks to **lesad** ([https://github.com/lesad710](https://github.com/lesad710)) for implementing the MTK Vulkan renderer fixes.

### Status & Bug Reports
The port is actively developed with AI-assisted engineering. On Snapdragon 870, `720p` max settings run at 60 FPS with clean audio; device-specific quirks may still occur on other SoCs.

When reporting bugs via GitHub Issues or Telegram, please include your **phone model / SoC** and attach the **log** (or use the built-in **Extra Logs** mode in the launcher).

### Community & Updates
- **Telegram:** [@lshkports](https://t.me/lshkports) — releases, devlogs, and test builds.

---

## Русский

Форк [nx2android](https://github.com/shirai91/nx2android) (MIT License) с кастомным Android-лаунчером, адаптивным сенсорным HUD и автоопределением GPU/CPU (Snapdragon Adreno / MediaTek Mali) для **Burnout Paradise Remastered** (`0100DBF01000A000`).

> [!IMPORTANT]
> **Игровые файлы и ключи в репозиторий не включены.** Для запуска требуется `RomFS` из вашей собственной легальной копии игры. `prod.keys` на телефон копировать не нужно — он нужен только один раз при извлечении `RomFS` на ПК.

### Системные требования
- **ОС:** Android 12+ (только `arm64-v8a` / 64-bit; в APK указан `minSdkVersion 29`, но нативный `libdmhost.so` собран под NDK API 31).
- **ОЗУ:** от 6 GB (рекомендуется 8 GB+).
- **GPU:** Vulkan 1.1+ (Adreno 6xx/7xx/8xx через Turnip / Purple / системный Vulkan; MediaTek Mali через встроенный PanVK 1.4.363 или системный Vulkan).
- **Проверено на практике:** на **Snapdragon 870 (Adreno 650)** в `720p` на максимальных настройках стабильные **60 FPS**, звук чистый без хрипов.

### Установка (готовый APK из Releases)
1. Скачайте `BPR_v2.0.0_full.apk` из раздела **Releases** (`v2.0.0`) — или `BPR_v2.0.0_patch.apk`, если обновляетесь поверх уже установленной версии.
2. Извлеките `RomFS` из вашего `.nsp` и поместите на устройство по пути:
   `/sdcard/Games/BPR/RomFS`
3. Установите APK, выдайте доступ к хранилищу и запустите игру через лаунчер.

### Что нового в `v2.0.0`
- **Единая нативная база и производительность:** порт пересобран на базе оптимизаций NFSHPR v2.1.0 (`DM_VK_BDA=1`, `DM_VK_RP=1`, zero-copy буферы и UBO, `DM_VK_INFLIGHT=2`, `376/376` запечённых де-максвеллизированных шейдеров, нативные патчи `20:9`). Звук не хрипит, на Snapdragon 870 в `720p` на максималках **60 FPS**.
- **Исправление текстур и меню:** починена загрузка несжатых 2D-текстур из CPU-пула (`cpu_content_tex`) и обновление кэша bindless-текстур — фоны, элементы `MAIN MENU` и иконки кнопок отображаются корректно.
- **Адаптивное сенсорное управление:** переключение HUD по состоянию игровых FSM (`BrnGame` / `UiMgr`) — кнопки скрываются на заставках/меню/загрузке и появляются в самой игре.
- **Лаунчер и диагностика:** быстрый лаунчер с проверкой обновлений при запуске, расширенный счётчик FPS (CPU/GPU ms), кнопка «Обратная связь» (GitHub + Telegram) и режим **Extra Logs**.

### Автоопределение железа
- **Snapdragon (Adreno 6xx/7xx):** Turnip (`libvulkan_freedreno.so` / `libvulkan.purple.so`), `GMEM ON`.
- **MediaTek (Dimensity / Mali / Immortalis):** Встроенный **PanVK 1.4.363** (`libvulkan_panfrost_jm.so` / `libvulkan_panfrost.so`) с автофоллбэком на системный Vulkan и нативными Mali-фиксами (`spv_no_clip`, фоллбэк `dualSrcBlend`, `gralloc_extra`).
- **Adreno 8xx / прочие:** Системный Vulkan / Purple.

### Структура
- `nx2android/` — нативный хост и Vulkan-бэкенд (HUD, FSR, бейкер шейдеров, нативные оптимизации и поддержка Mali/PanVK и Turnip)
- `launcher/` — исходники Android-лаунчера (`org.nx2a.bpr.launcher`)
- `LICENSE` — MIT License (`Copyright (c) 2026 seedds`)

### Авторы и благодарности
- **Базовый проект и движок порта:** [nx2android](https://github.com/shirai91/nx2android) (`seedds`)
- **Рендер под MediaTek (Mali):** огромная благодарность **lesad** ([https://github.com/lesad710](https://github.com/lesad710)) за доработку Vulkan-рендера под MTK.

### Баг-репорты и обратная связь
При баг-репортах в GitHub Issues или Telegram указывайте **модель телефона / процессор** и прикладывайте **лог** (можно снять через встроенный режим **Extra Logs** в лаунчере).

### Telegram-канал
- **Новости, обновления и тестовые сборки:** [@lshkports](https://t.me/lshkports)

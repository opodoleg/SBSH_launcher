# SBSH Launcher

Desktop-приложение на **PyQt6** для поиска и загрузки игр (через **qBittorrent Web UI**) и управления модами (**Steam Workshop / SteamCMD** и **Nexus Mods**) с единым графическим интерфейсом.

> [!NOTE]
> Для работы с модами Steam требуется установленный [SteamCMD](https://developer.valvesoftware.com/wiki/SteamCMD). Для загрузки игр — запущенный qBittorrent с включённым Web UI.

## Возможности

Реализовано в текущем коде:

- **Игры (`ui/games_tab.py`, `search.py`):** поиск раздач на RuTracker в фоновых потоках (`QThread`), скачивание `.torrent`-файлов и передача в qBittorrent через Web API.
- **Моды (`ui/mods_tab.py`, `Modl/`):**
  - **Steam Workshop:** поиск игр и модов через Steam API (`Modl/Steam_api.py`), загрузка через SteamCMD (`Modl/steamCmd.py`, `Modl/workshop.py`).
  - **Nexus Mods:** поиск модов и коллекций (`Modl/Nexus_api.py`) с использованием кук браузера (`browser_cookie3` + `curl_cffi`) или переменной `NEXUS_COOKIES` из `.env`.
- **Очередь загрузок (`modules/download_queue.py`, `ui/downloads_tab.py`):** потокобезопасная очередь загрузок модов, мониторинг торрентов в qBittorrent, докачка и сохранение состояния.
- **Мод-паки (`modules/mod_packs.py`, `ui/mod_packs_tab.py`):** пользовательские подборки модов с сохранением, статистикой скачивания и пакетной загрузкой.
- **Умная распаковка и сортировка (`modules/mod_extractor.py`, `modules/download_router.py`):** распаковка `.zip`, `.rar`, `.7z`, снятие папок-обёрток, маршрутизация файлов по расширениям (`download_rules.json`).
- **Индексация и очистка дубликатов (`modules/installed_mods.py`, `modules/downloaded_mods.py`, `modules/mod_pipeline.py`, `modules/duplicate_cleaner.py`):** учёт скачанных и установленных модов, пропуск уже существующих файлов, поиск и безопасное удаление дубликатов с отчётом.
- **Избранное и настройки (`ui/favorites_tab.py`, `ui/settings_tab.py`, `modules/favorites.py`, `modules/saved_games.py`):** хранение избранных игр/раздач и настроек путей через `QSettings`.

## Скриншот

<!-- Добавьте скриншот главного окна приложения -->
![SBSH Launcher](docs/screenshot.png)

## Структура проекта

```text
SBSH_launcher/
├── launcher.py              # Точка входа PyQt6 GUI (главное окно и вкладки)
├── search.py                # Поиск на RuTracker и отправка торрентов в qBittorrent
├── build_exe.py             # Скрипт сборки .exe через PyInstaller
├── build_exe.bat            # Обёртка для сборки .exe на Windows
├── SBSH_Launcher.spec       # Спецификация PyInstaller
├── download_rules.json      # Правила сортировки файлов по расширениям
├── requirements.txt         # Зависимости (используется сборкой и pip)
├── pyproject.toml           # Метаданные проекта, зависимости, конфиг ruff и pytest
├── .env.example             # Пример переменных окружения
├── Modl/                    # Интеграции со Steam и Nexus Mods
│   ├── Nexus_api.py
│   ├── Steam_api.py
│   ├── steamCmd.py
│   └── workshop.py
├── modules/                 # Бизнес-логика (очередь, распаковка, мод-паки, роутер)
│   ├── download_queue.py
│   ├── download_router.py
│   ├── downloaded_mods.py
│   ├── duplicate_cleaner.py
│   ├── favorites.py
│   ├── installed_mods.py
│   ├── mod_extractor.py
│   ├── mod_packs.py
│   ├── mod_pipeline.py
│   └── saved_games.py
├── ui/                      # Вкладки и стили PyQt6
│   ├── downloads_tab.py
│   ├── favorites_tab.py
│   ├── games_tab.py
│   ├── mod_packs_tab.py
│   ├── mods_tab.py
│   ├── settings_tab.py
│   └── styles.py
└── tests/                   # Юнит-тесты
    ├── test_duplicate_cleaner.py
    ├── test_installed_mods.py
    ├── test_mod_extractor.py
    └── test_mod_packs.py
```

## Установка и запуск из исходников

Требуется Python 3.10+ (рекомендуется 3.12).

```powershell
git clone https://github.com/opodoleg/SBSH_launcher.git
cd SBSH_launcher

# Вариант 1: через venv + pip
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt

# Вариант 2: через uv
uv venv venv
uv pip install --python venv\Scripts\python.exe -r requirements.txt

# Конфигурация (опционально)
Copy-Item .env.example .env

# Запуск приложения
python launcher.py
```

## Настройка окружения (`.env`)

Все переменные в `.env` опциональны; пути и URL qBittorrent также настраиваются во вкладке **Настройки** (хранятся через `QSettings`):

| Переменная | Назначение |
| --- | --- |
| `QB_URL` | Адрес Web UI qBittorrent (по умолчанию `http://localhost:8080`) |
| `QBITTORRENT_PATH` | Явный путь к `qbittorrent.exe` |
| `TORRENT_SAVE_PATH` | Папка сохранения игр по умолчанию |
| `STEAMCMD_PATH` | Путь к `steamcmd.exe` |
| `MODS_FOLDER` | Папка загрузки модов |
| `RUTRACKER_SESSION` | Значение cookie-сессии RuTracker (резервный вариант) |
| `CF_CLEARANCE` | Cookie `cf_clearance` (при необходимости) |
| `USER_AGENT` | Кастомный `User-Agent` |
| `NEXUS_COOKIES` | Строка cookies Nexus Mods (резервный вариант) |

## Сборка `.exe` (Windows)

Через batch-скрипт:

```powershell
.\build_exe.bat
```

Или напрямую через Python:

```powershell
.\venv\Scripts\python.exe build_exe.py
```

Скрипт вызывает PyInstaller с файлом `SBSH_Launcher.spec` и копирует готовый `SBSH_Launcher.exe` в корень проекта.

## Тесты и линтер

```powershell
pytest
ruff check .
```

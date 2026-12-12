# Спецификация дизайна: `computer-universal-access` для Antigravity (Windows & Cross-Platform)

- **Дата:** 2026-12-12
- **Базовый репозиторий:** `https://github.com/iddqdExe/computer-universal-access` (ветка `feat/windows-backend`, локальная ветка `feat/antigravity`)
- **Целевая платформа:** Windows 11 (с полным сохранением обратной совместимости с macOS и Claude Code)
- **Среда интеграции:** Google Antigravity (глобальный плагин `~/.gemini/config/plugins/computer-universal-access/`)

---

## 1. Цель и критерии успеха

Адаптировать MCP-сервер `computer-universal-access` (управление экраном, мышью, клавиатурой, окнами, буфером обмена и деревом доступности UI Automation) под среду Antigravity на Windows 11, сразу подключить его глобально для всех сессий и снабдить будущие проекты инструкциями и практическим навыком (skill) по тестированию и автоматизации GUI-приложений.

### Критерии успеха
1. Локальный форк в `C:\Users\Wurfila\.gemini\antigravity\scratch\computer-universal-access` собран через `uv` в `.venv` и проходит весь набор unit-тестов (`pytest`) и линтер (`ruff`).
2. `cua-mcp` корректно отвечает по протоколу MCP (stdio `initialize` / `tools/list`) и предоставляет все 26 инструментов управления компьютером.
3. Механизм `hand-back` адаптирован под строгий protojson-контракт lifecycle-хуков Antigravity (`PreInvocation`, `PreToolUse`, `Stop`) на Windows (`cmd /c`) и включён по умолчанию без нарушения обратной совместимости с Claude Code.
4. Глобальный плагин `computer-universal-access` в `C:\Users\Wurfila\.gemini\config\plugins\computer-universal-access\` автоматически обнаружен и активен (`disabled: false`) в Language Server Antigravity (`GetAllPlugins`), экспортируя MCP-сервер `cua-computer`, хуки, правила и skill.
5. Правила (`rules/AGENTS.md`) и навык (`skills/testing-with-computer-access/SKILL.md`) задают чёткий и проверенный на суб-агенте регламент использования и GUI/E2E-тестирования приложений в будущих проектах.

---

## 2. Архитектура и расположение файлов

Используется раздельная архитектура: чистый Git-репозиторий для кода/окружения и глобальный плагин Antigravity для подключения и инструкций.

### 2.1. Репозиторий MCP-сервера
`C:\Users\Wurfila\.gemini\antigravity\scratch\computer-universal-access\`
- `.venv\Scripts\cua-mcp.exe` — точка входа MCP-сервера, хука `hand-back` и утилиты `selftest`.
- `src/cua/config.py` — чтение `CUA_SESSION_ID` (с фолбэком на `CLAUDE_CODE_SESSION_ID`).
- `src/cua/core/handback.py` — двухпротокольная логика `hand-back` (Antigravity camelCase + Claude Code snake_case).
- `src/cua/cli.py` — обработка флага `--antigravity` / автоопределения Antigravity-событий и гарантированный вывод валидного JSON в `stdout`.
- `src/cua/win/apps.py` — расширенный поиск `host_app_pid()` с фолбэком на соседний GUI-процесс того же исполняемого файла (для мультипроцессной архитектуры Electron / Antigravity).
- `src/cua/server.py` — нейтральные формулировки сообщений и инструкций без жёсткой привязки к «Claude Code».

### 2.2. Глобальный плагин Antigravity
`C:\Users\Wurfila\.gemini\config\plugins\computer-universal-access\`
```text
~/.gemini/config/plugins/computer-universal-access/
├── plugin.json
├── README.md
├── mcp_config.json
├── hooks.json
├── rules/
│   └── AGENTS.md
└── skills/
    └── testing-with-computer-access/
        └── SKILL.md
```

---

## 3. Детальный дизайн компонентов

### 3.1. Конфигурация сессии (`src/cua/config.py`)
В Antigravity Language Server запускает один общий MCP-процесс на уровне приложения и не передаёт `CLAUDE_CODE_SESSION_ID`.
- В `load_settings()` поле `session_id` вычисляется как:
  ```python
  session_id = env.get("CUA_SESSION_ID") or env.get("CLAUDE_CODE_SESSION_ID") or None
  ```
- В `mcp_config.json` плагина задаётся `"env": { "CUA_SESSION_ID": "antigravity" }`.

### 3.2. Протокол `hand-back` для Antigravity (`src/cua/core/handback.py`, `src/cua/cli.py`)

#### Входной и выходной контракт Antigravity
Antigravity передаёт на `stdin` JSON в camelCase (`hookEventName`, `conversationId`, `invocationNum`, `continuationActive` и др.) и строго парсит `stdout` через protojson. Пустой `stdout` вызывает ошибку десериализации.

Определение режима Antigravity:
- передан аргумент CLI `--antigravity` (`cua-mcp hand-back --antigravity`), **или**
- входной объект `event` является `dict` и содержит ключ `"hookEventName"`.

Идентификатор маркера сессии в режиме Antigravity:
- `session_id = env.get("CUA_SESSION_ID") or "antigravity"` (проверяется через `valid_session(session_id)`).

Маппинг событий и обязательный JSON-ответ на `stdout`:

| Событие Antigravity (`hookEventName`) | Условие срабатывания | Действие с маркером `%TEMP%\cua-handback\<session_id>.json` | Ответ на `stdout` |
|---|---|---|---|
| `"PreInvocation"` | `event.get("invocationNum") == 0` | Удалить файл маркера (`unlink(missing_ok=True)`), бэкенд не создаётся | `{}` |
| `"PreInvocation"` | `event.get("invocationNum") != 0` | Ничего не делать (внутри текущего хода, в т.ч. после ответа на `ask_question`) | `{}` |
| `"PreToolUse"` | Файл маркера существует | Запомнить `restore_pid = front_app_pid()` (если `front != host_pid`) и вызвать `activate_app(host_pid)` | `{"decision": "allow"}` |
| `"Stop"` | Файл маркера существует и `not event.get("continuationActive")` | Запомнить `restore_pid = front_app_pid()` (если `front != host_pid`) и вызвать `activate_app(host_pid)` | `{"decision": "stop"}` |
| Прочие / ошибка в режиме Antigravity | Любое | Лог ошибки в `stderr` | Валидный JSON по типу `hookEventName` (`{"decision": "allow"}` для `PreToolUse`, `{"decision": "stop"}` для `Stop`, иначе `{}`), код выхода `0` |

Режим Claude Code (без `--antigravity` и без ключа `"hookEventName"`):
- Полностью сохраняет текущее поведение: чтение `session_id` и `hook_event_name`, абсолютно пустой `stdout` (`""`).

### 3.3. Поиск окна Antigravity (`src/cua/win/apps.py`)
В многопроцессных приложениях (Electron / Antigravity IDE / CLI) процесс `language_server.exe` может быть дочерним либо для главного оконного процесса `Antigravity.exe`, либо для фонового процесса того же бинарника.
1. Сначала выполняется существующий поиск `outermost_with_window(chain, with_window.__contains__, shell)` по цепочке предков `chain` до `explorer.exe`.
2. Если он вернул `None`, выполняется фолбэк `sibling_window_pid(chain, listed, process_exe, shell)`:
   - Для предков в `chain` ниже `shell` определяется имя исполняемого файла `exe` (в нижнем регистре без `.exe`).
   - Исключаются системные оболочки и раннеры (`cmd`, `powershell`, `pwsh`, `conhost`, `python`, `pythonw`, `uv`, `git`, `bash`, `sh`, `language_server`).
   - Если в `listed` (`windows.list_windows()`, отсортированном от переднего плана к заднему) есть видимое окно с тем же `w.exe == exe`, возвращается `w.pid` самого верхнего такого окна.

### 3.4. Сообщения сервера (`src/cua/server.py`)
- `OBSERVER_MESSAGE` заменяется на нейтральное сообщение:
  `"Another agent session controls this computer; only viewing tools work here."`
  Соответствующие проверки текста ошибки обновляются в `tests/test_server.py` и `tests/test_main_smoke.py`.
- Лог ошибки поиска хост-окна в `handback.py` заменяется на:
  `"cua: could not find the host app window: {exc!r}"`

### 3.5. Конфигурация плагина Antigravity

#### `plugin.json`
```json
{
  "name": "computer-universal-access",
  "displayName": "Computer Universal Access",
  "version": "0.2.0",
  "description": "Native desktop control and GUI testing MCP server for Windows and macOS: screenshots, mouse, keyboard, window targeting, UI Automation trees, and hand-back focus hooks.",
  "repository": "https://github.com/iddqdExe/computer-universal-access",
  "suggestedPrompts": [
    "Проверь готовность управления компьютером через check_setup и покажи список открытых окон",
    "Протестируй GUI запущенного десктопного приложения через ui_tree и оконные скриншоты",
    "Сделай скриншот окна приложения и проверь отклик элементов интерфейса"
  ]
}
```

#### `mcp_config.json`
Имя сервера выбрано с префиксом `cua-computer`, чтобы исключить глобальные коллизии имён MCP-серверов между плагинами:
```json
{
  "mcpServers": {
    "cua-computer": {
      "command": "C:\\Users\\Wurfila\\.gemini\\antigravity\\scratch\\computer-universal-access\\.venv\\Scripts\\cua-mcp.exe",
      "args": [],
      "env": {
        "CUA_SESSION_ID": "antigravity"
      }
    }
  }
}
```

#### `hooks.json`
На Windows Antigravity выполняет команды через `cmd /c` с рабочей директорией в корне плагина (конструкции `|| true` из bash не используются; сам `cua-mcp hand-back --antigravity` гарантирует код возврата `0`):
```json
{
  "cua-hand-back": {
    "enabled": true,
    "PreInvocation": [
      {
        "type": "command",
        "command": "\"C:\\Users\\Wurfila\\.gemini\\antigravity\\scratch\\computer-universal-access\\.venv\\Scripts\\cua-mcp.exe\" hand-back --antigravity",
        "timeout": 5
      }
    ],
    "PreToolUse": [
      {
        "matcher": "ask_question",
        "hooks": [
          {
            "type": "command",
            "command": "\"C:\\Users\\Wurfila\\.gemini\\antigravity\\scratch\\computer-universal-access\\.venv\\Scripts\\cua-mcp.exe\" hand-back --antigravity",
            "timeout": 5
          }
        ]
      }
    ],
    "Stop": [
      {
        "type": "command",
        "command": "\"C:\\Users\\Wurfila\\.gemini\\antigravity\\scratch\\computer-universal-access\\.venv\\Scripts\\cua-mcp.exe\" hand-back --antigravity",
        "timeout": 5
      }
    ]
  }
}
```

---

## 4. Инструкции для будущих проектов (`rules/AGENTS.md` и `SKILL.md`)

### 4.1. Постоянные правила (`rules/AGENTS.md`)
Компактный файл (< 1500 байт), автоматически активный во всех проектах, пока плагин включён:
1. **Маршрутизация инструментов:**
   - Обычные веб-страницы и веб-приложения в браузере -> делегировать встроенному суб-агенту `browser`.
   - Нативные десктопные приложения (Win32, WPF, WinUI, Electron, Tauri, Qt, Flutter Desktop, Python GUI, игры/лаунчеры), системные окна ОС (проводник, нативные файловые диалоги, трей) и кросс-оконные сценарии -> использовать MCP-сервер `cua-computer`.
2. **Обязательная активация навыка:** перед запуском GUI-тестирования или многошаговой автоматизации через `cua-computer` агент обязан прочитать навык `testing-with-computer-access`.
3. **Инварианты безопасности:**
   - Всегда передавать `target` (имя приложения или `window_id` из `list_windows`) во все пишущие действия (`click`, `drag`, `mouse_down`, `scroll`, `type_text`, `key`, `run_sequence`), чтобы исключить ввод в чужое окно.
   - Никогда не вводить пароли, токены и секреты.
   - При получении ошибки `"Stopped by the user"` (нажат `Ctrl+Alt+Esc`) немедленно остановиться и спросить разрешение пользователя в чате перед вызовом `resume`.

### 4.2. Навык тестирования и использования (`skills/testing-with-computer-access/SKILL.md`)
Разрабатывается по циклу RED-GREEN-REFACTOR (`writing-skills`) и покрывает:
- **Когда применять (`description`):** начинается с `"Use when..."` — тестирование, проверка UI, отладка или автоматизация десктопных/оконных приложений (Electron, Tauri, Win32, WPF, Qt, Flutter, игр), нативных диалогов ОС или взаимодействия между окнами.
- **Протокол GUI/E2E-тестирования будущих проектов:**
  1. **Pre-flight:** `check_setup` (проверка DPI, экрана, UIA, хоткея) -> запуск собираемого приложения (или `launch_app`) -> `list_windows` для получения точного `window_id` и имени процесса.
  2. **Оконная изоляция и координаты:** вызов `screenshot(window=<id>, detail="high")` переводит сессию в локальные пиксели этого окна (дешевле по токенам, чётче мелкий текст, захватывает открытые меню и попапы окна). Напоминание о разнице систем координат: координаты после оконного скриншота локальны для картинки окна, а для глобальных координат дисплея передаётся `display=N`.
  3. **Accessibility-first взаимодействия:** сначала `ui_tree(scope="window", interactive_only=True)` + `click_element` / `focus_element`; переход к пиксельным `click(x, y, target=<id>)` только для canvas/кастомного рендера или элементов вне UIA.
  4. **Особенности ввода на Windows:**
     - На Windows модификатор `cmd` соответствует клавише `Win`, поэтому для буфера обмена и горячих клавиш приложения использовать `ctrl+c`, `ctrl+v`, `ctrl+a` (в отличие от macOS).
     - Для кириллицы, длинных строк, эмодзи и полей с автодополнением (адресные строки, combobox) использовать `clipboard_set` + `key("ctrl+v", target=<id>)` вместо посимвольного `type_text` (с сохранением и восстановлением исходного текста буфера, если он важен).
     - Для каскадных меню, hover-подсказок и drag-and-drop использовать один атомарный вызов `run_sequence(..., target=<id>)`.
  5. **Ограничения целостности Windows (UIPI):** окна с правами Администратора (Task Manager и др.), UAC и экран блокировки недоступны для непривилегированного ввода — агент не должен зацикливаться на повторах при ответе `"Not done: ... runs as administrator"`.
  6. **Чистое завершение теста:** закрыть запущенное тестовое окно проекта, вызвать `release_all` (если использовались `key_down`/`mouse_down` или тест прервался) и зафиксировать результаты (скриншот + статус проверок).

---

## 5. Обработка ошибок и тестирование реализации

### 5.1. Unit- и интеграционные тесты в репозитории
- Все существующие тесты `tests/core/`, `tests/win/` и `tests/test_*.py` продолжают проходить.
- Новые unit-тесты:
  - `tests/core/test_config_log.py`: приоритет `CUA_SESSION_ID` над `CLAUDE_CODE_SESSION_ID`.
  - `tests/core/test_handback.py` и `tests/test_cli.py`:
    - `PreInvocation` с `invocationNum == 0` удаляет маркер `antigravity.json`, не строит бэкенд и выводит `{}`;
    - `PreInvocation` с `invocationNum == 1` сохраняет маркер (в т.ч. `restore_pid`) и выводит `{}`;
    - `PreToolUse` при наличии маркера сохраняет `restore_pid`, активирует `host_pid` и выводит `{"decision": "allow"}`;
    - `Stop` при наличии маркера активирует `host_pid` и выводит `{"decision": "stop"}`, а при `continuationActive: true` не перехватывает фокус;
    - сбой `make_backend()` или битый JSON на входе при `--antigravity` пишет лог в `stderr`, но всё равно выводит валидный JSON в `stdout` без исключений;
    - старый протокол Claude Code по-прежнему оставляет `stdout` пустым.
  - `tests/win/test_apps_logic.py`: тест `sibling_window_pid` (фолбэк поиска окна Antigravity/Electron у соседнего процесса с тем же `exe` и игнорирование системных шеллов).

### 5.2. Дымовая проверка подключения в Antigravity
1. Сборка `.venv` через `uv sync` и запуск `uv run pytest` + `uv run ruff check src tests`.
2. Проверка бинарника `.venv\Scripts\cua-mcp.exe` через отправку JSON-RPC `initialize` и `tools/list` по stdio (подтверждение списка из 26 инструментов) и прогон `cua-mcp.exe hand-back --antigravity` через `cmd /c`.
3. Проверка загрузки плагина через локальный RPC Language Server `GetAllPlugins` — подтверждение `name: "computer-universal-access"`, `disabled: false`, наличия `mcp: ["cua-computer"]`, `hooks: true`, `rules` и `skills: ["testing-with-computer-access"]`.
4. Проверка навыка `testing-with-computer-access` на суб-агенте (baseline без скилла vs выполнение со скиллом).

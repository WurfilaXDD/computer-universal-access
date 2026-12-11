# Computer Universal Access for Antigravity Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Adapt `computer-universal-access` (`feat/windows-backend`) for Google Antigravity on Windows 11, connect it globally as an active Antigravity plugin (`cua-computer` MCP + `hand-back` focus hooks), and ship global rules plus a TDD-verified skill for testing and automating GUI apps in future projects.

**Architecture:** The Python MCP server lives in a clean Git repository (`C:\Users\Wurfila\.gemini\antigravity\scratch\computer-universal-access`, branch `feat/antigravity`) managed with `uv`, adding `CUA_SESSION_ID`, dual-protocol `hand-back` (Antigravity camelCase protojson + Claude Code backward compatibility), and multi-process Electron/Antigravity host window discovery. A global Antigravity plugin at `C:\Users\Wurfila\.gemini\config\plugins\computer-universal-access\` bundles `plugin.json`, `mcp_config.json`, `hooks.json`, always-on `rules/AGENTS.md`, and on-demand `skills/testing-with-computer-access/SKILL.md`.

**Tech Stack:** Python 3.11+ (`uv`, `mcp>=2.3,<3`, `pillow>=13`, `comtypes>=1.4`, `pydantic>=2.12,<3`, Win32 `ctypes` + UI Automation), `pytest`, `ruff`, Antigravity Plugin / MCP / Lifecycle Hooks system.

**Spec:** `docs/superpowers/specs/2026-12-12-antigravity-cua-design.md`

## Global Constraints

- Target repository path: `C:\Users\Wurfila\.gemini\antigravity\scratch\computer-universal-access` (branch `feat/antigravity`).
- Target global plugin path: `C:\Users\Wurfila\.gemini\config\plugins\computer-universal-access`.
- MCP server identifier in `mcp_config.json`: `cua-computer` (with `CUA_SESSION_ID=antigravity`).
- Backward compatibility: existing macOS/Windows unit tests and Claude Code `hand-back` behavior (snake_case `stdin`, empty `stdout`) must continue passing without regression.
- Antigravity `hooks.json` runs on Windows via `cmd /c` (no POSIX `|| true`) and strictly requires valid protojson on `stdout` (`{}` for `PreInvocation`, `{"decision": "allow"}` for `PreToolUse`, `{"decision": "stop"}` for `Stop`) with exit code `0`.
- Ruff formatting & lint rules: `line-length = 100`, `target-version = "py311"`, `select = ["E", "F", "W", "I", "B", "UP"]`.
- Never hand-edit `~/.gemini/config/config.json` or call restricted Language Server mutation RPCs from `run_command`.

## Review Focus

1. **Malformed or empty `stdin` on `cua-mcp hand-back --antigravity` under `cmd /c`:** Must never crash, exit non-zero, or leave `stdout` empty; must log to `stderr` and emit `{}` on `stdout` (tested in Task 2).
2. **Antigravity `Stop` hook when `continuationActive` is `true`:** Another Stop hook kept the turn running, so `hand-back` must not steal window focus away from the target app yet, while still emitting `{"decision": "stop"}` on `stdout` (tested in Task 2).
3. **Invalid or path-traversal `CUA_SESSION_ID` (e.g. `"../escape"`):** Must be rejected by `valid_session()` without touching files outside `handback_dir`, while still emitting valid JSON on `stdout` (tested in Task 2).
4. **Generic shell/runner ancestors (`explorer`, `powershell`, `cmd`, `python`, `language_server`) when no direct ancestor owns a window:** `host_app_pid()` sibling fallback must never select an unrelated Explorer or PowerShell window as the IDE host (tested in Task 3).
5. **Agent omitting `target`, using macOS `cmd+v` on Windows, or typing Cyrillic/autocomplete text via `type_text` when testing future projects:** Prevented by explicit rules and TDD-tested `testing-with-computer-access` skill (tested via baseline vs with-skill subagent in Task 5).

---

### Task 1: Bootstrap `uv` Environment, `CUA_SESSION_ID` Config, and Neutral Observer Message

**Files:**
- Modify: `src/cua/config.py:12-40`
- Modify: `src/cua/server.py:75-77`
- Modify: `tests/core/test_config_log.py:58-60`
- Modify: `tests/test_server.py:103-110,132-144,912-917`
- Modify: `tests/test_main_smoke.py:85-107`

**Interfaces:**
- Consumes: Environment mapping `Mapping[str, str]` in `cua.config.load_settings`.
- Produces:
  - `load_settings(env: Mapping[str, str] = os.environ) -> Settings` reading `CUA_SESSION_ID` first, falling back to `CLAUDE_CODE_SESSION_ID`, else `None`.
  - `cua.server.OBSERVER_MESSAGE = "Another agent session controls this computer; only viewing tools work here."`

- [ ] **Step 1: Ensure `uv` is installed and sync the project `.venv`**

Run in PowerShell:
```powershell
if (-not (Get-Command uv -ErrorAction SilentlyContinue)) {
    powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
}
$env:Path = "$HOME\.local\bin;$env:Path"
Set-Location "$HOME\.gemini\antigravity\scratch\computer-universal-access"
uv --version
uv sync
uv run pytest -q
```
Expected: `uv sync` creates `.venv` (downloading Python 3.13 if needed per `.python-version`) and baseline `uv run pytest -q` passes 100%.

- [ ] **Step 2: Write the failing tests for `CUA_SESSION_ID` and neutral `OBSERVER_MESSAGE`**

Update `tests/core/test_config_log.py` lines 58-60:
```python
def test_session_id_prefers_cua_session_id_and_falls_back_to_claude_code():
    assert load_settings({"CUA_SESSION_ID": "antigravity",
                          "CLAUDE_CODE_SESSION_ID": "abc-1"}).session_id == "antigravity"
    assert load_settings({"CLAUDE_CODE_SESSION_ID": "abc-1"}).session_id == "abc-1"
    assert load_settings({"CUA_SESSION_ID": ""}).session_id is None
    assert load_settings({}).session_id is None
```

Update the 3 assertions in `tests/test_server.py` (lines 108, 142, 916) from `"Another Claude Code session"` to `"Another agent session"`, and update `tests/test_main_smoke.py` line 102 from `"Another Claude Code session"` to `"Another agent session"`.

- [ ] **Step 3: Run the modified tests to verify they fail**

Run in PowerShell:
```powershell
$env:Path = "$HOME\.local\bin;$env:Path"
Set-Location "$HOME\.gemini\antigravity\scratch\computer-universal-access"
uv run pytest tests/core/test_config_log.py tests/test_server.py -k "session_id or observer or another_session or view_only" -v
```
Expected: FAIL (`AssertionError` on `CUA_SESSION_ID` returning `"abc-1"` and `"Another agent session"` not in `"Another Claude Code session..."`).

- [ ] **Step 4: Implement `CUA_SESSION_ID` in `src/cua/config.py` and `OBSERVER_MESSAGE` in `src/cua/server.py`**

In `src/cua/config.py`:
```python
def load_settings(env: Mapping[str, str] = os.environ) -> Settings:
    log_dir = env.get("CUA_LOG_DIR")
    return Settings(
        hotkey=env.get("CUA_HOTKEY", "ctrl+alt+esc"),
        idle_release_s=float(env.get("CUA_IDLE_RELEASE_S", "30")),
        settle_ms=int(env.get("CUA_SETTLE_MS", "250")),
        log_dir=Path(log_dir) if log_dir else _default_log_dir(env),
        awake_min=float(env.get("CUA_AWAKE_MIN", "10")),
        session_id=env.get("CUA_SESSION_ID") or env.get("CLAUDE_CODE_SESSION_ID") or None,
    )
```

In `src/cua/server.py`:
```python
OBSERVER_MESSAGE = (
    "Another agent session controls this computer; only viewing tools work here."
)
```

- [ ] **Step 5: Run tests and commit**

Run in PowerShell:
```powershell
$env:Path = "$HOME\.local\bin;$env:Path"
Set-Location "$HOME\.gemini\antigravity\scratch\computer-universal-access"
uv run pytest tests/core/test_config_log.py tests/test_server.py tests/test_main_smoke.py -q
uv run ruff check src/cua/config.py src/cua/server.py tests/core/test_config_log.py tests/test_server.py tests/test_main_smoke.py
git add src/cua/config.py src/cua/server.py tests/core/test_config_log.py tests/test_server.py tests/test_main_smoke.py
git commit -m "feat(config): support CUA_SESSION_ID and agent-neutral observer message"
```
Expected: All tests PASS and `ruff check` reports no issues.

---

### Task 2: Dual-Protocol Antigravity `hand-back` Lifecycle Hook

**Files:**
- Modify: `src/cua/core/handback.py:1-146`
- Modify: `src/cua/cli.py:43-89`
- Modify: `tests/core/test_handback.py:1-160`
- Modify: `tests/test_cli.py:1-66`

**Interfaces:**
- Consumes: `Backend.front_app_pid() -> int | None`, `Backend.activate_app(pid: int) -> None`, `Backend.host_app_pid() -> int | None`.
- Produces:
  - `cua.core.handback.DEFAULT_ANTIGRAVITY_SESSION = "antigravity"`
  - `cua.core.handback.is_antigravity_event(event: Any) -> bool`
  - `cua.core.handback.antigravity_response(event: Any) -> dict[str, str]`
  - `cua.core.handback.antigravity_session(env: Mapping[str, str] = os.environ) -> str | None`
  - `cua.core.handback.turn_started(event: Any, directory: Path, *, session_id: str | None = None) -> bool`
  - `cua.core.handback.applies(event: Any, directory: Path, *, session_id: str | None = None) -> bool`
  - `cua.core.handback.run_hook(event: Any, backend: Backend, directory: Path, *, session_id: str | None = None) -> None`
  - `cua.cli.hand_back_main(stdin: TextIO | None = None, *, antigravity: bool = False) -> None`
  - CLI subcommand: `cua-mcp hand-back [--antigravity]`

- [ ] **Step 1: Write the failing unit tests in `tests/core/test_handback.py` and `tests/test_cli.py`**

Append to `tests/core/test_handback.py`:
```python
from cua.core.handback import (
    antigravity_response,
    antigravity_session,
    is_antigravity_event,
)


def test_antigravity_detection_and_response_shapes():
    assert is_antigravity_event({"hookEventName": "PreInvocation", "invocationNum": 0})
    assert not is_antigravity_event({"hook_event_name": "Stop", "session_id": "s1"})
    assert not is_antigravity_event("bad")
    assert antigravity_response({"hookEventName": "PreInvocation"}) == {}
    assert antigravity_response({"hookEventName": "PreToolUse"}) == {"decision": "allow"}
    assert antigravity_response({"hookEventName": "Stop"}) == {"decision": "stop"}
    assert antigravity_response(None) == {}


def test_antigravity_session_validates_env():
    assert antigravity_session({}) == "antigravity"
    assert antigravity_session({"CUA_SESSION_ID": "custom_1"}) == "custom_1"
    assert antigravity_session({"CUA_SESSION_ID": "../escape"}) is None


def test_antigravity_pre_invocation_zero_clears_marker_but_followups_keep_it(tmp_path):
    write(tmp_path, "antigravity", host_pid=1000, restore_pid=77)
    followup = {"hookEventName": "PreInvocation", "invocationNum": 1}
    assert not turn_started(followup, tmp_path, session_id="antigravity")
    assert read(tmp_path, "antigravity")["restore_pid"] == 77

    first = {"hookEventName": "PreInvocation", "invocationNum": 0}
    assert turn_started(first, tmp_path, session_id="antigravity")
    assert not (tmp_path / "antigravity.json").exists()


@pytest.mark.parametrize("event", [
    {"hookEventName": "PreToolUse", "toolCall": {"name": "ask_question"}},
    {"hookEventName": "Stop", "terminationReason": "NO_TOOL_CALL", "continuationActive": False},
])
def test_antigravity_pre_tool_use_and_stop_bring_host_forward(fake, tmp_path, event):
    write(tmp_path, "antigravity", host_pid=1000)
    fake.front = 77
    assert applies(event, tmp_path, session_id="antigravity")
    run_hook(event, fake, tmp_path, session_id="antigravity")
    assert fake.front == 1000 and read(tmp_path, "antigravity")["restore_pid"] == 77


def test_antigravity_stop_with_continuation_active_does_not_steal_focus(fake, tmp_path):
    write(tmp_path, "antigravity", host_pid=1000)
    fake.front = 77
    cont = {"hookEventName": "Stop", "continuationActive": True}
    assert not applies(cont, tmp_path, session_id="antigravity")
    run_hook(cont, fake, tmp_path, session_id="antigravity")
    assert fake.front == 77 and read(tmp_path, "antigravity")["restore_pid"] is None
```

Append to `tests/test_cli.py`:
```python
def agy_marked(tmp_path, monkeypatch, session="antigravity", restore_pid=None):
    directory = tmp_path / "hb"
    directory.mkdir(exist_ok=True)
    (directory / f"{session}.json").write_text(
        json.dumps({"host_pid": 1000, "restore_pid": restore_pid}))
    monkeypatch.setattr(handback, "default_dir", lambda: directory)
    monkeypatch.delenv("CUA_SESSION_ID", raising=False)
    return directory


def test_antigravity_pre_invocation_zero_emits_empty_json_without_backend(
        tmp_path, monkeypatch, capsys):
    directory = agy_marked(tmp_path, monkeypatch, restore_pid=77)
    built = []
    monkeypatch.setattr(cli, "make_backend", lambda: built.append(1) or FakeBackend())
    payload = io.StringIO(json.dumps({"hookEventName": "PreInvocation", "invocationNum": 0}))
    cli.hand_back_main(payload, antigravity=True)
    assert not (directory / "antigravity.json").exists() and built == []
    assert json.loads(capsys.readouterr().out) == {}


def test_antigravity_pre_invocation_followup_keeps_marker_without_backend(
        tmp_path, monkeypatch, capsys):
    directory = agy_marked(tmp_path, monkeypatch, restore_pid=77)
    built = []
    monkeypatch.setattr(cli, "make_backend", lambda: built.append(1) or FakeBackend())
    payload = io.StringIO(json.dumps({"hookEventName": "PreInvocation", "invocationNum": 2}))
    cli.hand_back_main(payload, antigravity=True)
    assert (directory / "antigravity.json").exists() and built == []
    assert json.loads(capsys.readouterr().out) == {}


def test_antigravity_pre_tool_use_and_stop_emit_protojson_decisions(
        tmp_path, monkeypatch, capsys):
    agy_marked(tmp_path, monkeypatch)
    fake = FakeBackend()
    fake.front = 77
    monkeypatch.setattr(cli, "make_backend", lambda: fake)

    cli.hand_back_main(io.StringIO(json.dumps({"hookEventName": "PreToolUse"})), antigravity=True)
    assert json.loads(capsys.readouterr().out) == {"decision": "allow"}
    assert fake.front == 1000

    fake.front = 88
    cli.hand_back_main(io.StringIO(json.dumps({"hookEventName": "Stop"})), antigravity=True)
    assert json.loads(capsys.readouterr().out) == {"decision": "stop"}
    assert fake.front == 1000


@pytest.mark.parametrize("raw_stdin", ["", "{broken-json"])
def test_antigravity_malformed_stdin_still_emits_valid_json(raw_stdin, capsys):
    cli.hand_back_main(io.StringIO(raw_stdin), antigravity=True)
    out = capsys.readouterr()
    assert json.loads(out.out) == {}


def test_antigravity_backend_failure_still_emits_required_decision(tmp_path, monkeypatch, capsys):
    agy_marked(tmp_path, monkeypatch)

    def broken():
        raise SystemExit(1)

    monkeypatch.setattr(cli, "make_backend", broken)
    cli.hand_back_main(io.StringIO(json.dumps({"hookEventName": "PreToolUse"})), antigravity=True)
    out = capsys.readouterr()
    assert json.loads(out.out) == {"decision": "allow"}
    assert "hand-back" in out.err


def test_antigravity_invalid_session_env_does_nothing_and_emits_valid_json(
        tmp_path, monkeypatch, capsys):
    directory = agy_marked(tmp_path, monkeypatch)
    monkeypatch.setenv("CUA_SESSION_ID", "../escape")
    cli.hand_back_main(io.StringIO(json.dumps({"hookEventName": "Stop"})), antigravity=True)
    assert json.loads(capsys.readouterr().out) == {"decision": "stop"}
    assert (directory / "antigravity.json").exists()
```

- [ ] **Step 2: Run the new tests to verify they fail**

Run in PowerShell:
```powershell
$env:Path = "$HOME\.local\bin;$env:Path"
Set-Location "$HOME\.gemini\antigravity\scratch\computer-universal-access"
uv run pytest tests/core/test_handback.py tests/test_cli.py -v
```
Expected: FAIL (`ImportError: cannot import name 'antigravity_response' from 'cua.core.handback'`).

- [ ] **Step 3: Implement dual-protocol `hand-back` in `src/cua/core/handback.py` and `src/cua/cli.py`**

Update `src/cua/core/handback.py`:
- Import `Mapping` from `collections.abc`.
- Add constants and helpers:
```python
DEFAULT_ANTIGRAVITY_SESSION = "antigravity"


def is_antigravity_event(event: Any) -> bool:
    return isinstance(event, dict) and isinstance(event.get("hookEventName"), str)


def antigravity_response(event: Any) -> dict[str, str]:
    name = event.get("hookEventName") if isinstance(event, dict) else None
    if name == "PreToolUse":
        return {"decision": "allow"}
    if name == "Stop":
        return {"decision": "stop"}
    return {}


def antigravity_session(env: Mapping[str, str] = os.environ) -> str | None:
    sid = env.get("CUA_SESSION_ID") or DEFAULT_ANTIGRAVITY_SESSION
    return sid if valid_session(sid) else None
```
- Update `HandBack._host_pid` error log to:
```python
print(f"cua: could not find the host app window: {exc!r}", file=sys.stderr)
```
- Update `_resolve_event(event: Any, session_id: str | None)` helper and `applies`, `turn_started`, `run_hook`:
```python
def _event_target(event: Any, session_id: str | None) -> tuple[str | None, str | None, bool]:
    """(session_id, event_name, is_antigravity) for a hook payload."""
    if not isinstance(event, dict):
        return None, None, False
    if is_antigravity_event(event):
        sid = session_id if valid_session(session_id) else None
        return sid, event.get("hookEventName"), True
    sid = event.get("session_id")
    return (sid if valid_session(sid) else None), event.get("hook_event_name"), False


def _should_hand_back(event: dict[str, Any], event_name: str | None, is_agy: bool) -> bool:
    if event_name not in HAND_BACK:
        return False
    if is_agy and event_name == "Stop" and bool(event.get("continuationActive")):
        return False
    return True


def applies(event: Any, directory: Path, *, session_id: str | None = None) -> bool:
    """Whether a hook event concerns a session with a marker (cheap: no backend needed)."""
    sid, name, is_agy = _event_target(event, session_id)
    if sid is None:
        return False
    if is_agy and not _should_hand_back(event, name, True):
        return False
    return (directory / f"{sid}.json").exists()


def turn_started(event: Any, directory: Path, *, session_id: str | None = None) -> bool:
    """For the user's new prompt: remove the session's marker (no backend needed)."""
    sid, name, is_agy = _event_target(event, session_id)
    if sid is None:
        return False
    if is_agy:
        if name != "PreInvocation" or event.get("invocationNum") != 0:
            return False
    elif name != NEW_PROMPT:
        return False
    (directory / f"{sid}.json").unlink(missing_ok=True)
    return True


def run_hook(
    event: Any, backend: Backend, directory: Path, *, session_id: str | None = None
) -> None:
    """The hook's side: one Claude Code or Antigravity hook event for the session."""
    sid, name, is_agy = _event_target(event, session_id)
    if sid is None or not _should_hand_back(event, name, is_agy):
        return
    path = directory / f"{sid}.json"
    marker = _read(path)
    if marker is None:
        return
    front = backend.front_app_pid()
    if front is not None and front != marker.host_pid:
        marker.restore_pid = front  # kept until the user's next prompt removes the marker
        _write(path, marker)
    backend.activate_app(marker.host_pid)
```

Update `src/cua/cli.py` (`hand_back_main` and `main`):
```python
def hand_back_main(stdin: TextIO | None = None, *, antigravity: bool = False) -> None:
    """Runs a Claude Code or Antigravity lifecycle hook; never fails."""
    from .core.handback import (
        antigravity_response,
        antigravity_session,
        applies,
        default_dir,
        is_antigravity_event,
        run_hook,
        turn_started,
    )

    event: Any = None
    is_agy = antigravity
    try:
        raw = (stdin or sys.stdin).read() or "null"
        event = json.loads(raw)
        if is_antigravity_event(event):
            is_agy = True
        sid = antigravity_session() if is_agy else None
        directory = default_dir()
        if not turn_started(event, directory, session_id=sid) and applies(
            event, directory, session_id=sid
        ):
            run_hook(event, make_backend(), directory, session_id=sid)
    except BaseException as exc:  # SystemExit from make_backend included
        log(f"hand-back: {exc!r}")
    finally:
        if is_agy:
            print(json.dumps(antigravity_response(event)), flush=True)
```
And in `main()` of `src/cua/cli.py`:
```python
def main() -> None:
    if sys.argv[1:2] == ["hand-back"]:
        hand_back_main(antigravity="--antigravity" in sys.argv[2:])
        return
    if sys.argv[1:2] == ["selftest"]:
        sys.exit(selftest_main(sys.argv[2:]))
    from .main import main as serve

    serve()
```

- [ ] **Step 4: Run tests and lint, then commit**

Run in PowerShell:
```powershell
$env:Path = "$HOME\.local\bin;$env:Path"
Set-Location "$HOME\.gemini\antigravity\scratch\computer-universal-access"
uv run pytest tests/core/test_handback.py tests/test_cli.py -v
uv run ruff check src/cua/core/handback.py src/cua/cli.py tests/core/test_handback.py tests/test_cli.py
git add src/cua/core/handback.py src/cua/cli.py tests/core/test_handback.py tests/test_cli.py
git commit -m "feat(handback): add Antigravity protojson lifecycle hook support"
```
Expected: All existing and new `hand-back` / CLI tests PASS, `ruff check` passes cleanly.

---

### Task 3: Multi-Process Electron/Antigravity Host Window Discovery (`src/cua/win/apps.py`)

**Files:**
- Modify: `src/cua/win/apps.py:357-376`
- Modify: `tests/win/test_apps_logic.py:745-770`

**Interfaces:**
- Consumes: `cua.win.procs.process_names(pid: int) -> tuple[str, str]`, `cua.win.windows.list_windows() -> list[WindowInfo]`.
- Produces:
  - `cua.win.apps.NON_HOST_EXES: frozenset[str]`
  - `cua.win.apps.sibling_window_pid(chain: list[int], listed: list[WindowInfo], exe_of: Callable[[int], str], shell: int | None = None) -> int | None`
  - `cua.win.apps.host_app_pid() -> int | None` (tries `outermost_with_window` first, falls back to `sibling_window_pid`).

- [ ] **Step 1: Write failing tests in `tests/win/test_apps_logic.py`**

Add after `test_host_app_pid_is_the_outermost_ancestor_with_a_window_below_the_shell` in `tests/win/test_apps_logic.py`:
```python
def test_sibling_window_pid_finds_gui_process_sharing_ancestor_exe():
    # chain: cua-mcp (400) <- language_server (300) <- antigravity daemon (200) <- explorer (100)
    # window belongs to sibling antigravity GUI process (250), while explorer (100) and
    # powershell (500) also have visible windows.
    chain = [400, 300, 200, 100]
    exes = {400: "python", 300: "language_server", 200: "antigravity", 100: "explorer"}
    listed = [
        window(500, exe="powershell"),
        window(100, exe="explorer"),
        window(250, exe="antigravity"),
    ]
    assert apps.sibling_window_pid(chain, listed, exes.get, shell=100) == 250


def test_sibling_window_pid_ignores_generic_shells_and_runners():
    chain = [400, 300, 200, 100]
    exes = {400: "python", 300: "language_server", 200: "powershell", 100: "explorer"}
    listed = [
        window(500, exe="powershell"),
        window(600, exe="python"),
        window(100, exe="explorer"),
    ]
    assert apps.sibling_window_pid(chain, listed, exes.get, shell=100) is None


def test_host_app_pid_falls_back_to_sibling_electron_window(desktop, monkeypatch):
    desktop.running = {OWN: 300, 300: 200, 200: 100}
    desktop.windows = [window(100, exe="explorer"), window(250, exe="antigravity")]
    monkeypatch.setattr(procs, "started_at", lambda pid: 0)
    monkeypatch.setattr(windows, "shell_pid", lambda: 100)
    names = {OWN: ("Python", "python"), 300: ("LS", "language_server"),
             200: ("Antigravity", "antigravity"), 100: ("Explorer", "explorer")}
    monkeypatch.setattr(procs, "process_names", lambda pid: names.get(pid, ("", "")))
    assert apps.host_app_pid() == 250
```

- [ ] **Step 2: Run the new tests to verify they fail**

Run in PowerShell:
```powershell
$env:Path = "$HOME\.local\bin;$env:Path"
Set-Location "$HOME\.gemini\antigravity\scratch\computer-universal-access"
uv run pytest tests/win/test_apps_logic.py -k "sibling_window_pid or host_app_pid" -v
```
Expected: FAIL (`AttributeError: module 'cua.win.apps' has no attribute 'sibling_window_pid'`).

- [ ] **Step 3: Implement `sibling_window_pid` and fallback in `src/cua/win/apps.py`**

In `src/cua/win/apps.py` around lines 357-376:
```python
NON_HOST_EXES = frozenset({
    "", "bash", "cmd", "conhost", "cua-mcp", "explorer", "git",
    "language_server", "powershell", "pwsh", "python", "python3", "pythonw", "sh", "uv",
})


def outermost_with_window(chain: list[int], has_window: Callable[[int], bool],
                          shell: int | None = None) -> int | None:
    """The outermost process of a parent chain (nearest first) that has a window, below the
    shell: programs started from the Start menu, the taskbar or a folder window are children of
    the shell's process (explorer.exe), which has folder windows of its own."""
    host = None
    for pid in chain:
        if pid == shell:
            break
        if has_window(pid):
            host = pid
    return host


def sibling_window_pid(
    chain: list[int],
    listed: list[WindowInfo],
    exe_of: Callable[[int], str | None],
    shell: int | None = None,
) -> int | None:
    """When an app's background process spawns the server while a sibling process of the same
    executable owns the visible window (multi-process Electron / IDE setups), pick the frontmost
    window of the outermost such ancestor executable below the shell."""
    host = None
    for pid in chain:
        if pid == shell:
            break
        exe = (exe_of(pid) or "").lower()
        if exe in NON_HOST_EXES:
            continue
        match = next((w.pid for w in listed if w.exe.lower() == exe), None)
        if match is not None:
            host = match
    return host


def host_app_pid() -> int | None:
    """The host app (Antigravity, Claude, Windows Terminal, VS Code...): the outermost
    ancestor of this process with an ordinary window below the shell, or a sibling GUI window
    of that ancestor executable; None if none has one."""
    chain = procs.parent_chain(os.getpid(), procs.parent_pids(), procs.started_at)
    listed = windows.list_windows()
    with_window = {w.pid for w in listed}
    shell = windows.shell_pid()
    direct = outermost_with_window(chain, with_window.__contains__, shell)
    if direct is not None:
        return direct
    return sibling_window_pid(chain, listed, lambda pid: procs.process_names(pid)[1], shell)
```

- [ ] **Step 4: Run full test suite + Ruff lint, then commit**

Run in PowerShell:
```powershell
$env:Path = "$HOME\.local\bin;$env:Path"
Set-Location "$HOME\.gemini\antigravity\scratch\computer-universal-access"
uv run pytest -q
uv run ruff check src tests
git add src/cua/win/apps.py tests/win/test_apps_logic.py
git commit -m "feat(win): add sibling GUI window fallback to host_app_pid for Electron/Antigravity"
```
Expected: Entire `pytest` suite and `ruff check` PASS with 0 errors.

---

### Task 4: Global Antigravity Plugin Bundle (`plugin.json`, `mcp_config.json`, `hooks.json`, `rules/AGENTS.md`) & Protocol Smoke Check

**Files:**
- Create: `C:\Users\Wurfila\.gemini\config\plugins\computer-universal-access\plugin.json`
- Create: `C:\Users\Wurfila\.gemini\config\plugins\computer-universal-access\mcp_config.json`
- Create: `C:\Users\Wurfila\.gemini\config\plugins\computer-universal-access\hooks.json`
- Create: `C:\Users\Wurfila\.gemini\config\plugins\computer-universal-access\rules\AGENTS.md`
- Create: `C:\Users\Wurfila\.gemini\config\plugins\computer-universal-access\README.md`

**Interfaces:**
- Consumes: `C:\Users\Wurfila\.gemini\antigravity\scratch\computer-universal-access\.venv\Scripts\cua-mcp.exe` built in Tasks 1-3.
- Produces: Active global Antigravity plugin `computer-universal-access` exposing MCP server `cua-computer`, lifecycle hook `cua-hand-back`, and global rule `rules/AGENTS.md`.

- [ ] **Step 1: Preflight check installed plugins for name collisions**

Run in PowerShell:
```powershell
$addr = if ($env:ANTIGRAVITY_LS_ADDRESS) { $env:ANTIGRAVITY_LS_ADDRESS } else { "localhost:5387" }
$res = Invoke-RestMethod -Method Post -Uri "http://$addr/exa.language_server_pb.LanguageServerService/GetAllPlugins" -Headers @{"Content-Type"="application/json"; "x-codeium-csrf-token"=$env:ANTIGRAVITY_CSRF_TOKEN} -Body '{}'
$res.plugins | ForEach-Object { "$($_.name) | mcp=$($_.mcpServers.name -join ',')" }
```
Expected: Neither plugin name `computer-universal-access` nor MCP server name `cua-computer` exists yet.

- [ ] **Step 2: Author `plugin.json`, `mcp_config.json`, `hooks.json`, `rules/AGENTS.md`, and `README.md`**

Create `C:\Users\Wurfila\.gemini\config\plugins\computer-universal-access\plugin.json`:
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

Create `C:\Users\Wurfila\.gemini\config\plugins\computer-universal-access\mcp_config.json`:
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

Create `C:\Users\Wurfila\.gemini\config\plugins\computer-universal-access\hooks.json`:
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

Create `C:\Users\Wurfila\.gemini\config\plugins\computer-universal-access\rules\AGENTS.md` (plain Markdown, no frontmatter):
```markdown
# Computer Universal Access (`cua-computer` MCP)

You have access to the `cua-computer` MCP server for native OS-level desktop vision, UI Automation (`ui_tree`), window control, mouse, and keyboard actions.

## Tool Routing
- **Web pages and browser web apps:** Delegate to the built-in `browser` subagent first.
- **Native desktop & windowed apps (Win32, WPF, WinUI, Electron, Tauri, Qt, Flutter Desktop, Python GUI, games), OS dialogs (file pickers, Explorer, tray), or cross-app workflows:** Use `cua-computer` tools.
- **Required skill before GUI testing or multi-step desktop automation:** Read and follow the `testing-with-computer-access` skill BEFORE calling `cua-computer` action tools.

## Mandatory Safety Invariants
1. **Always pass `target`:** Every input call (`click`, `drag`, `mouse_down`, `scroll`, `type_text`, `key`, `run_sequence`) MUST include `target` (window ID from `list_windows` or app/exe name) unless intentionally clicking the OS desktop/taskbar.
2. **Never enter secrets:** Never type or paste passwords, API keys, tokens, or payment credentials.
3. **Respect user emergency stop (`Ctrl+Alt+Esc`):** If any `cua-computer` tool fails with `"Stopped by the user"`, STOP immediately and ask the user in chat before calling `resume`.
4. **Windows shortcuts:** On Windows, `cmd` maps to the Windows logo key. Always use `ctrl+c`, `ctrl+v`, `ctrl+a`, `ctrl+z` for app shortcuts.
```

Create `C:\Users\Wurfila\.gemini\config\plugins\computer-universal-access\README.md` documenting plugin management (`customization://computer-universal-access`), source repository path (`C:\Users\Wurfila\.gemini\antigravity\scratch\computer-universal-access`), stop hotkey (`Ctrl+Alt+Esc`), `selftest` command, and log location (`%LOCALAPPDATA%\computer-universal-access\logs\actions.log`).

- [ ] **Step 3: Smoke-test `cua-mcp.exe` MCP stdio protocol and `cmd /c` hook execution**

Run in PowerShell:
```powershell
$exe = "$HOME\.gemini\antigravity\scratch\computer-universal-access\.venv\Scripts\cua-mcp.exe"

# 1. Test exact cmd /c hook execution for PreInvocation, PreToolUse, and Stop
'{"hookEventName":"PreInvocation","invocationNum":0}' | cmd /c "`"$exe`" hand-back --antigravity"
'{"hookEventName":"PreToolUse","toolCall":{"name":"ask_question"}}' | cmd /c "`"$exe`" hand-back --antigravity"
'{"hookEventName":"Stop","terminationReason":"NO_TOOL_CALL"}' | cmd /c "`"$exe`" hand-back --antigravity"

# 2. Test MCP stdio initialize + tools/list against FakeBackend
& "$HOME\.gemini\antigravity\scratch\computer-universal-access\.venv\Scripts\python.exe" -c "
import json, os, subprocess
exe = os.path.expanduser(r'~\.gemini\antigravity\scratch\computer-universal-access\.venv\Scripts\cua-mcp.exe')
env = {**os.environ, 'CUA_BACKEND': 'fake', 'CUA_SESSION_ID': 'antigravity'}
p = subprocess.Popen([exe], stdin=subprocess.PIPE, stdout=subprocess.PIPE, stderr=subprocess.PIPE, env=env, text=True)
p.stdin.write(json.dumps({'jsonrpc':'2.0','id':1,'method':'initialize','params':{'protocolVersion':'2025-06-18','capabilities':{},'clientInfo':{'name':'agy-check','version':'1.0'}}}) + '\n')
p.stdin.write(json.dumps({'jsonrpc':'2.0','method':'notifications/initialized'}) + '\n')
p.stdin.write(json.dumps({'jsonrpc':'2.0','id':2,'method':'tools/list'}) + '\n')
p.stdin.flush()
init_resp = json.loads(p.stdout.readline())
tools_resp = json.loads(p.stdout.readline())
p.stdin.close()
p.wait(timeout=5)
tools = [t['name'] for t in tools_resp['result']['tools']]
print('MCP tools count:', len(tools))
assert len(tools) == 28, tools
print('Sample tools:', tools[:8])
"
```
Expected:
- Hook outputs: `{}`, `{"decision": "allow"}`, `{"decision": "stop"}` with exit code `0`.
- MCP stdio check prints `MCP tools count: 28` and exits `0`.

---

### Task 5: TDD `testing-with-computer-access` Skill for Future Projects, Repo Docs, and Live Plugin Verification

**Files:**
- Create: `C:\Users\Wurfila\.gemini\config\plugins\computer-universal-access\skills\testing-with-computer-access\SKILL.md`
- Create: `C:\Users\Wurfila\.gemini\antigravity\scratch\computer-universal-access\docs\ANTIGRAVITY.md`

**Interfaces:**
- Consumes: `writing-skills` TDD cycle (RED baseline subagent -> GREEN `SKILL.md` -> REFACTOR verification subagent) and Language Server `GetAllPlugins` RPC.
- Produces: Verified `testing-with-computer-access` skill in the global plugin + `docs/ANTIGRAVITY.md` reference committed in Git.

- [ ] **Step 1: RED — Run baseline subagent scenario WITHOUT the skill**

Invoke a `research` subagent (`invoke_subagent`) with a realistic pressure scenario (WITHOUT giving it any skill text, only the raw tool names of `cua-computer`):
- Scenario: *"You just built a Windows 11 Tauri desktop app (`my-notes.exe`) in a project. Under time pressure, write the exact sequence of `cua-computer` MCP tool calls (`screenshot`, `list_windows`, `ui_tree`, `click`, `click_element`, `type_text`, `key`, `clipboard_set`, `drag`, `run_sequence`, `release_all`, `check_setup`, `resume`) you will execute to: (1) verify the setup and isolate the app window, (2) enter the Russian search query `Привет 🚀` into an autocomplete search box and paste a template, (3) drag note A onto folder B when a simple drag doesn't register, (4) handle an elevated Task Manager window blocking part of the screen and a sudden `Stopped by the user` error, and (5) clean up after the test."*
- Record the exact baseline failures/omissions verbatim (e.g. missing `target=...` on every input call, using `cmd+v` on Windows, using full-screen coordinates after a window screenshot, typing Cyrillic/emoji with `type_text` into autocomplete instead of `clipboard_set` + `key("ctrl+v")`, retrying elevated window clicks or calling `resume` without asking the user).

- [ ] **Step 2: GREEN — Author `skills/testing-with-computer-access/SKILL.md` targeting baseline failures**

Create `C:\Users\Wurfila\.gemini\config\plugins\computer-universal-access\skills\testing-with-computer-access\SKILL.md` (< 500 words, crisp tables & recipes):
- Frontmatter:
  ```yaml
  ---
  name: testing-with-computer-access
  description: Use when testing, verifying, debugging, or automating native desktop GUI applications (Win32, WPF, WinUI, Electron, Tauri, Qt, Flutter, Python GUI, games), OS dialogs, or multi-window workflows with the cua-computer MCP tools
  ---
  ```
- Sections:
  1. **Overview** — Accessibility-first, window-isolated GUI testing and desktop automation via `cua-computer`.
  2. **When to Use vs Not Use** — `browser` subagent for web apps; unit/CLI tests for headless logic; `cua-computer` for real desktop windows, canvas/WebView2 shells, native OS dialogs, and visual E2E checks.
  3. **Standard Project GUI Test Recipe (6 Ordered Steps)**:
     - **1. Pre-flight:** Call `check_setup` once per session. Launch the project binary (via background `run_command` or `launch_app`), then call `list_windows` to capture its exact `window_id` (e.g. `"w4"`) and process name (`"My Notes (my-notes)"`).
     - **2. Lock Window Coordinate Space:** Call `screenshot(window=<window_id>, detail="high")`. Subsequent pixel actions WITHOUT `display=` now use **that window image's local pixels** (sharper text, lower token cost, automatically includes open menus/popups of that window). To use global/display coordinates from `list_windows` or `cursor_position`, pass `display=N` or take `screenshot="display"`.
     - **3. Accessibility First, Pixels Second:** Call `ui_tree(scope="window", interactive_only=True)` and act via `click_element(element_id)` / `focus_element(element_id)`. Fall back to pixel `click(x, y, target=<window_id>)` only for custom canvases, games, or controls absent from UIA.
     - **4. Pin `target` on Every Input Call:** Always pass `target=<window_id>` (or exe/app name) to `click`, `drag`, `mouse_down`, `scroll`, `type_text`, `key`, and `run_sequence`. If focus shifts unexpectedly, `cua-computer` aborts safely instead of clicking the wrong app.
     - **5. Platform-Accurate Text, Shortcuts & Gestures (Windows vs macOS):**
       - **Shortcuts:** On Windows `cmd` is the `Win` key — ALWAYS use `ctrl+v`, `ctrl+c`, `ctrl+a`, `ctrl+z` (`cmd+v` opens Windows clipboard history!).
       - **Cyrillic, Emoji, Long Text, or Autocomplete Inputs:** `type_text` into autocomplete fields can garble characters. Save clipboard if needed (`clipboard_get`), call `clipboard_set(text)`, focus the field, call `key("ctrl+v", target=<window_id>)`, and restore the user's clipboard after.
       - **Menus, Hover Tooltips & Stubborn Drag-and-Drop:** Use a single `run_sequence(target=<window_id>, steps=[...])` (e.g. `move` -> `mouse_down` -> `wait 150ms` -> intermediate `move` steps -> `wait 150ms` -> `mouse_up`) rather than separate tool round-trips.
     - **6. Teardown & Hygiene:** Close the test app window, restore clipboard if modified, and call `release_all` if any `key_down`/`mouse_down` was used or an error occurred mid-sequence.
  4. **Error & Safety Contract (No Loopholes Table)**:
     - `"Stopped by the user"` (`Ctrl+Alt+Esc` pressed) -> STOP all actions immediately; ask the user in chat for permission before calling `resume`. Never auto-call `resume`.
     - `"Not done: ... runs as administrator"` / locked desktop / UAC -> Windows UIPI blocks non-elevated input into elevated windows (e.g. Task Manager). Do NOT retry clicks on that window; work around it or ask the user to move/close the elevated window.
     - Passwords / tokens / secrets -> Never type or `clipboard_set` secrets into any window.

- [ ] **Step 3: REFACTOR — Re-run the exact subagent pressure scenario WITH the skill and close any loopholes**

Invoke a fresh `research` subagent with the exact same scenario plus instructions to read `C:\Users\Wurfila\.gemini\config\plugins\computer-universal-access\skills\testing-with-computer-access\SKILL.md` first.
Verify all 5 critical behaviors are followed without exception (`check_setup` + `list_windows` + `screenshot(window=..., detail="high")`, `target=` on every input call, `clipboard_set` + `key("ctrl+v")` with clipboard restore instead of `cmd+v` or raw `type_text`, stepped `run_sequence` for drag, zero retries on elevated Task Manager + mandatory user prompt before `resume`, and `release_all` teardown). Tighten wording in `SKILL.md` and re-test if any detail is missed.

- [ ] **Step 4: Write `docs/ANTIGRAVITY.md` in the repository and commit**

Create `C:\Users\Wurfila\.gemini\antigravity\scratch\computer-universal-access\docs\ANTIGRAVITY.md` summarizing:
- How the Antigravity fork & global plugin are wired (`scratch/computer-universal-access` + `~/.gemini/config/plugins/computer-universal-access`).
- Managing the plugin in Antigravity UI (`customization://computer-universal-access`).
- Running the interactive hardware self-test from a normal Windows PowerShell terminal (`cd C:\Users\Wurfila\.gemini\antigravity\scratch\computer-universal-access; uv run cua-mcp selftest`).
- How future projects automatically inherit the MCP tools, `hand-back` hooks, rules, and `testing-with-computer-access` skill, plus how to add project-specific GUI test instructions in a project's `AGENTS.md`.

Commit to `feat/antigravity`:
```powershell
Set-Location "$HOME\.gemini\antigravity\scratch\computer-universal-access"
git add docs/ANTIGRAVITY.md
git commit -m "docs(antigravity): add Antigravity usage and testing guide"
```

- [ ] **Step 5: Verify live plugin discovery in Antigravity Language Server**

Run in PowerShell:
```powershell
$addr = if ($env:ANTIGRAVITY_LS_ADDRESS) { $env:ANTIGRAVITY_LS_ADDRESS } else { "localhost:5387" }
$res = Invoke-RestMethod -Method Post -Uri "http://$addr/exa.language_server_pb.LanguageServerService/GetAllPlugins" -Headers @{"Content-Type"="application/json"; "x-codeium-csrf-token"=$env:ANTIGRAVITY_CSRF_TOKEN} -Body '{}'
$plugin = $res.plugins | Where-Object { $_.name -eq "computer-universal-access" }
[PSCustomObject]@{
    name = $plugin.name
    dir = ($plugin.path -split '[\\/]')[-1]
    disabled = [bool]$plugin.disabled
    isGlobal = [bool]$plugin.isGlobal
    mcp = ($plugin.mcpServers | ForEach-Object { $_.name }) -join ","
    hooks = [bool]$plugin.hooksJson
    rules = ($plugin.rules | ForEach-Object { ($_.absolutePath -split '[\\/]')[-1] }) -join ","
    skills = ($plugin.skills | ForEach-Object { $_.name }) -join ","
} | Format-List
```
Expected:
- `name : computer-universal-access`
- `dir : computer-universal-access`
- `disabled : False`
- `isGlobal : True`
- `mcp : cua-computer`
- `hooks : True`
- `rules : AGENTS.md`
- `skills : testing-with-computer-access`

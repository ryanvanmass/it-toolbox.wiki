# Contributing

Thanks for helping. This page is the practical guide: set up, run, test, and the conventions that keep the codebase consistent. For how the pieces fit together, read [Architecture](Architecture) next.

## Set up

Requires **Python 3.11+**.

```bash
git clone https://github.com/ryanvanmass/it-toolbox.git
cd it-toolbox
python -m venv .venv
source .venv/bin/activate            # Windows: .venv\Scripts\activate
pip install -e ".[dev]"
python -m it_toolbox
```

- `.[dev]` adds `pytest` and `pytest-qt`.
- For the embedded SPICE console (Linux) create the venv with `--system-site-packages`; see [QEMU and SPICE](QEMU-and-SPICE#requirements).
- Runtime dependencies are declared in `pyproject.toml` (PySide6, google-auth, requests, websockets, platformdirs, pyte, ptyprocess/pywinpty, PyGObject on Linux, pyrage, cryptography, bcrypt, **paramiko**, …). If tests fail to import with `ModuleNotFoundError: paramiko`, your environment predates that dependency; reinstall with `pip install -e ".[dev]"`.
- `python-glinet` (GPLv3) is intentionally **not** a dependency. See the pattern under [Conventions](#conventions).

## Run the tests

```bash
QT_QPA_PLATFORM=offscreen python -m pytest -q
```

The `offscreen` platform means no real window is needed. Tests are organised as `tests/core/`, `tests/widgets/`, and `tests/modules/<module>/`, plus `tests/test_app.py` and `tests/test_main.py` for the shell.

> **There is no CI job that runs the tests on pull requests.** The GitHub workflows only build packages and releases. Run the suite locally before you push.

### Known flaky tests

Two tests fail intermittently on a clean `main`. Don't let them hold up your change, but don't assume a failure elsewhere is theirs without checking:

- `test_refresh_project_reloads_both_categories`: a race where a manual refresh is skipped because the first load's result hasn't been delivered yet.
- `test_double_clicking_a_remote_file_downloads_it_to_the_local_pane` (FTP browser): the test's fake session records a download before it writes the file, so the assertion can read the file too early. Rare.

### Writing tests that don't crash the suite

Widgets report failed background calls with a **blocking modal `QMessageBox.warning(...)`**. Headless, nothing dismisses it, so a background call that fails *unexpectedly* during a test doesn't fail the test. It hangs or aborts the whole pytest process (`double free or corruption` from `QDialog::exec`). The rules that avoid this:

1. **Mock every external call**: subprocesses, network, the filesystem outside `tmp_path`. If something can be triggered *indirectly* (selecting a table row that auto-fetches details), mock that too. Identity Management tests once sent real requests to JumpCloud this way.
2. **Wait for background work you started** (`qtbot.waitUntil(...)`) rather than ending the test with tasks in flight. A task that outlives its test can run *after* `monkeypatch` has undone your mock, hit the real function, and report the error into a *different* test.
3. If a test expects a dialog, patch it yourself (`monkeypatch.setattr(module.QMessageBox, "warning", ...)`).

`tests/conftest.py` enforces rules 1 and 2 automatically with two autouse fixtures: one drains in-flight background tasks **before** the test's mocks are undone, and one makes an unmocked `QMessageBox.warning/critical/information/question/about` raise an `AssertionError` naming the call, instead of blocking. A test that expects a dialog still patches it itself, and that patch wins. If you see that assertion, something in your test reached a real error path it didn't mock.

## Conventions

- **Keep logic out of the UI.** Protocol and process logic lives in `core/`, Qt widgets in `widgets/`, and features in `modules/`. See [Architecture](Architecture).
- **Never touch widgets from a worker thread.** Use `async_utils.run_in_background(fn, on_result=..., on_error=...)`; the callbacks run on the main thread.
- **Guard callbacks that touch widgets.** A result can arrive after its tab was closed: wrap those in `try/except RuntimeError: pass` (the established idiom), or check `shiboken6.isValid(item)` for tree items. An unguarded one raises inside the Qt event loop and can corrupt *other* tests.
- **Talk between modules with signals, not imports.** For example, `core/auth/auth_events.account_changed` keeps Settings' gcloud status and Connection Manager's GCP tree in sync.
- **Isolate API field mapping.** Keep JSON-to-model translation in the client modules (`jumpcloud_client.py`, `glinet_client.py`) so a wrong field name is a one-file fix. Unexpected shapes shouldn't ripple into models or UI.
- **Optional or GPL dependencies are imported defensively** (`try: import … except ImportError: X = None`) and are never listed in `pyproject.toml` or vendored. `python-glinet`, FreeRDP's native libraries, and PyGObject/SPICE all follow this.
- **Secrets are never stored in plaintext.** Use the encrypt/decrypt helpers in `core/settings.py` (age, to the user's SSH key).
- **Don't hand-edit generated code.** `core/rdp/_freerdp3_bindings.py` is generated by `scripts/generate_freerdp_bindings.py`; regenerate it instead.
- **Match the surrounding style.** Comments here explain *why*; keep them accurate.

## Pull requests

- Branch from `main` and open a PR. Keep changes focused. Unrelated fixes belong in their own PR.
- Describe what you verified and what you couldn't. This project values that honesty (see [Known Limitations](Known-Limitations)).
- Only cut a pre-release beta when a maintainer asks; see [Releasing](Releasing).
- Engineering notes for larger features live in `docs/*-status.md`. Add or update one when you finish a substantial feature, following the existing "what's done / what's *not* verified / how to pick this up" shape.

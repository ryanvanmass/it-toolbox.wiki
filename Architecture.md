# Architecture

A map of the codebase for contributors. The app is a PySide6 (Qt) desktop application under `src/it_toolbox/`.

## Layout

```
src/it_toolbox/
  __main__.py     entry point (python -m it_toolbox / it-toolbox); logging setup
  app.py          MainWindow: sidebar, module stack, shared session-tab pane
  core/           logic and clients: settings, async helper, tunnels, RDP/SPICE
                  layers, rclone/FTP/SFTP clients, update checker
  widgets/        Qt widgets built on core/: terminal, RDP, SPICE, file browsers,
                  GL.iNet dashboard
  modules/        one package per top-level feature (see below)
  resources/      icons, and scripts shipped with the app (scripts/*.ps1)
  wsl_helper/     Qt-free helper that runs inside the Windows WSL distro (see below)
tests/            mirrors the above: tests/core, tests/widgets, tests/modules/<name>
```

`core/` is *mostly* free of UI logic and independently testable; the exceptions that use Qt are `async_utils.py` and `auth/auth_events.py`.

## Modules

Each sidebar entry is a **module**: a `ToolModule` subclass (`modules/__init__.py`) in `modules/<name>/module.py`, with its view in `ui/main_view.py`. `modules/registry.py` lists them in sidebar order:

1. Connection Manager 2. Shell Launcher 3. Cloud Storage 4. General Tools 5. Identity Management 6. Settings

Every module except Settings is also in `OPTIONAL_MODULES`. That list builds the checkboxes in Settings → Modules, and `load_modules` skips any module whose id is in `disabled_modules.json`, so a hidden module is never constructed. **General Tools** is a container module: its view owns a sidebar tree and routes clicks, menus and tab closes to each tool (`ui/mbox_tool.py`, `eml_tool.py`, `sftp_test_tool.py`, `ftp_test_tool.py`, `proftpd_tool.py`, `hosting_tool.py`, `scheduler_tool.py`). `mbox_tool` and `eml_tool` share the `RecentFilesTool` base, and both viewers share `widgets/message_view.py`; the FTP load tester subclasses the SFTP one through small hooks. The ProFTPD, Hosting and Scheduler managers run a Cockpit module's helper over SSH+sudo (`core/remote_helper.py` is the reusable layer). Long jobs can report progress with `async_utils.run_in_background_with_progress` and `StatusTask.set_progress()`, which drives the status bar's shared progress bar. The **Cockpit** module (`modules/cockpit/`, `core/cockpit_machines.py`) lists those managers per machine: one SSH login runs a root script that detects which helpers are installed, and the managers take an optional shared `credentials` dict so passwords are asked once per machine per session (`prompt_to_retry` in `remote_helper_widget`). The embedded terminal (`terminal_widget.py`) feeds output through pyte's `ByteStream` with an alternate screen and xterm-style key encoding. To add a utility, add a tool class there rather than a new module.

`ToolModule` defines:

| Member | Purpose |
|---|---|
| `id`, `display_name` | Stable key and sidebar label |
| `uses_shared_tabs` | `False` for modules that never open session tabs (Settings); the shell then hides the tab pane and gives the module the space |
| `create_widget()` | The module's main view (cached) |
| `create_sidebar_widget()` | Optional navigation nested under the module's sidebar entry, usually a tree |
| `build_context_menu(parent)` | Optional right-click menu on the module's name |
| `try_close_tab(widget)` | Called for each module when a shared tab is closed; return `True` if the tab was yours and you tore it down |

Modules that open sessions are constructed with the shared `QTabWidget`.

## The window shell (`app.py`)

`MainWindow` composes:

- a **module list** and, below it, a stack of each module's **sidebar widget**;
- a **stack of module views** (`_CurrentPageStackedWidget`, which reports only the current page's size so a tall page doesn't starve the tabs);
- one **shared session-tab pane** used by every module, so a session opened from any module stays visible and switchable. Closing a tab is routed through each module's `try_close_tab`.

## Background work

`core/async_utils.run_in_background(fn, on_result, on_error)` runs `fn` on a Qt thread pool and delivers the result or exception on the **main thread** through queued signals. Runnables are kept alive until delivery. It's the only sanctioned way to do slow work (gcloud, network, subprocesses) from the UI. Two consequences to remember:

- results can arrive after the widget is gone, so callbacks touching widgets must be guarded;
- tests must wait for or drain that work (see [Contributing](Contributing#writing-tests-that-dont-crash-the-suite)).

## Cross-module communication

Modules don't import each other's views. `core/auth/auth_events.py` provides a singleton with an `account_changed` signal. Settings emits it after a gcloud sign-in or sign-out (and Connection Manager's tree "Sign out" emits it too); Connection Manager loads or clears its GCP tree in response, and Settings' status label follows. Prefer a small shared signal like this over coupling views.

## Native and protocol clients: the three-layer pattern

Embedded RDP, embedded SPICE and the IAP tunnel all follow the same split:

1. **Protocol layer** in `core/`, with no Qt dependency in its logic: `core/rdp/freerdp_client.py` (ctypes over `libfreerdp3`; struct bindings in the generated `_freerdp3_bindings.py`), `core/spice/spice_session.py` (PyGObject), `core/iap_tunnel.py` (a reimplementation of the Cloud SDK's IAP WebSocket protocol).
2. **A worker/bridge** that runs it on its own thread and turns events into Qt signals: `core/rdp/rdp_session_worker.py`, `core/spice/spice_session_worker.py`, `core/tunnel_session.py`.
3. **A widget** in `widgets/` that paints frames and forwards input: `rdp_widget.py`, `spice_widget.py`; the terminal is `terminal_widget.py` (pyte for terminal emulation over a pty via `pty_backend.py`: `ptyprocess` on POSIX, `pywinpty` on Windows).

RDP details worth knowing: frames are BGRX32 so they map byte-for-byte onto `QImage.Format_RGB32`; input uses a hand-written scancode table plus Unicode input; the display and clipboard channels are `disp.py` and `cliprdr.py`.

## Connection Manager internals

`modules/connection_manager/ui/main_view.py` is the largest file. The tree's roots (GCP, QEMU, Manual, GL.iNet) are independent: clearing and rebuilding one family mustn't disturb the others (`_apply_project_selection` and `_set_signed_out` rebuild the non-GCP roots for this reason). Family-specific clients sit beside it: `gcp_client.py`, `qemu_client.py`, `qemu_provisioning.py`, `glinet_client.py`. Three tunnel helpers cover different needs: `core/iap_tunnel.py` (GCP VMs, over IAP), `core/ssh_tunnel.py` (a generic `ssh -N -L` forward, used to reach a Manual connection through an SSH gateway), and `core/qemu_tunnel.py` (the SPICE port of a remote libvirt host, built on `ssh_tunnel`). An SSH *session* is the embedded terminal running the `ssh` client. SFTP/FTP go through `core/ftp_client.py` (paramiko).

## Linux-only tools and the WSL bridge

`virsh`, `virt-install` and the SPICE client only exist on Linux, so the app reaches them through a small abstraction that also works on Windows:

- `core/linux_tools.py` is a **registry** of Linux tools (id, probe command, Debian packages, native install hint). It drives the Windows distro build, availability checks and Settings.
- `core/linux_backend.py` runs those tools **natively** on Linux, or through `wsl.exe -d it-toolbox --exec …` on Windows (`WslBackend`). `qemu_client` and `qemu_provisioning` call `get_backend().run(...)` instead of `subprocess.run`.
- `core/wsl_distro.py` manages the distro: status (read from the registry and a version marker, without spawning `wsl.exe`), download with SHA-256 check, import/update/remove, and SSH key sync.
- `it_toolbox.wsl_helper` is a PySide6-free process inside the distro, reached over a token-authenticated loopback socket. Its `spice` service runs the same Qt-free `SpiceSessionRunner` the Linux build uses in-process, and `RemoteSpiceWorker` gives `SpiceWidget` the same signals as the local worker, so the widget doesn't change.
- The rootfs is built by `packaging/wsl/` and `package-wsl.yml` ([Releasing](Releasing#wsl-rootfs-releases-windows-linux-tools)).

To add a Linux tool: add a `LinuxTool` entry, bump `ROOTFS_VERSION` and publish a new rootfs, run it via `linux_backend.get_backend().run([...])`, and gate the feature on `linux_backend.is_tool_available("<id>")`. Only if it needs a live stream, add a service under `wsl_helper/` and register it in `wsl_helper/__main__.py`. The repository's `docs/wsl-interconnect-plan.md` has the full design.

## Subprocesses on Windows

A console program started from a GUI app on Windows gets its own visible console window unless told otherwise. Pass `**no_window_kwargs()` from `core/subprocess_utils.py` to every captured-output `subprocess.run` / `Popen` (it adds `CREATE_NO_WINDOW` on Windows and nothing elsewhere), or users see a terminal flash on each call.

## Persistence and secrets

`core/settings.py` owns everything the app saves (and `core/config_backup.py` zips it up for Settings' Backup & Restore, picking files by suffix so a new setting file is included automatically): JSON/plain files in a per-user data dir ([Security and Data](Security-and-Data#where-your-data-lives)) and the age/SSH-key encryption helpers for secrets. GCP credentials are never stored by the app; `core/auth/gcp_auth.py` shells out to `gcloud` and mints a fresh access token per call.

## Adding a module

1. Create `modules/<name>/` with `module.py` (a `ToolModule` subclass) and `ui/main_view.py`.
2. Put clients and models beside them; keep logic in the client, mapping in one place.
3. Register it in `modules/registry.py` (order = sidebar order). Pass the shared `tabs` if it opens sessions; set `uses_shared_tabs = False` if not.
4. Use `run_in_background` for slow work; guard widget callbacks.
5. If it needs a secret, use `core/settings.py`'s encryption helpers. If it needs an external tool, check availability up front and degrade to a clear message, and expose its status in **Settings → Integrations**.
6. Add tests under `tests/modules/<name>/` that mock every external call.

## Packaging

Linux packages vendor a venv under `/usr/share/it-toolbox/venv`; the Windows installer bundles Python's embeddable distribution with the app `pip install`ed into it. Both are built by scripts in `packaging/` and driven by the workflows in `.github/workflows/`. See [Releasing](Releasing).

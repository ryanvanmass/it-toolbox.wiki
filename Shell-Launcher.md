# Shell Launcher

Shell Launcher finds the shells installed on **this machine** and opens any of them in the app's embedded terminal, in a tab alongside your other sessions. It needs no account, no network, and no extra tools.

## Using it

1. Select **Shell Launcher** in the sidebar. The discovered shells are listed beneath it.
2. **Double-click** a shell to open it in a new terminal tab.
3. Close the tab to end that shell. Quitting the app closes every shell it started, so nothing is left running in the background.

**Refresh** (right-click the module name or the list) re-runs discovery, for example after you install a new shell.

Terminal text size is set in [Settings → Terminal Font Size](Settings#terminal-font-size). It applies to newly opened tabs, and the same terminal is used for SSH sessions from [Connection Manager](Connection-Manager).

## What runs in the terminal

The embedded terminal (used here and for SSH sessions) handles full-screen programs. tmux, nano and vim start and draw in color with their status and help bars. Arrow and function keys, Alt shortcuts (such as nano's `M-U`), Ctrl+symbol keys and bracketed paste are sent the way xterm sends them, and quitting a full-screen program brings the shell's earlier output back. Wide lines are no longer cut off behind a horizontal scrollbar. The shell is started with `TERM=xterm-256color`, which fixes tmux's "terminal does not support clear" error when the app was started from a desktop entry. Verified on Linux with tmux, nano and vi; **Windows (ConPTY), macOS and real desktop sessions have not been tried**.

## Which shells appear

**Linux and macOS**

- Everything listed in `/etc/shells` that exists and is executable, with duplicates collapsed (on systems where `/bin` is a link to `/usr/bin`, `/bin/bash` and `/usr/bin/bash` show once).
- Plus `zsh`, `fish`, `pwsh`, `nu`, `dash`, `tcsh` and `ksh` if they're on your `PATH` even when `/etc/shells` doesn't mention them.

**Windows**

- Command Prompt (`cmd.exe`) and Windows PowerShell (`powershell.exe`) always.
- PowerShell 7 (`pwsh.exe`) and **Git Bash**, when found.
- One **WSL: `<distro>`** entry per installed WSL distribution. That includes `it-toolbox`, the app's own distro, if you've set up [Linux tools](Settings#linux-tools-wsl).

## Verification status

Shell discovery and launching were built and verified on **Linux**. The maintainers' notes record the **Windows** pieces (reading the WSL distro list, finding Git Bash, and spawning `cmd`/PowerShell/WSL through the terminal backend) as written from documented behaviour but **not confirmed on a real Windows machine**. If the Windows list doesn't match what's installed, or a shell opens to nothing, please report it. See [Known Limitations](Known-Limitations).

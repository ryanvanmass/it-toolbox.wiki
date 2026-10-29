# Settings

Settings is one page with five categories, listed under **Settings** in the sidebar: **General**, **Integrations**, **Remote Desktop**, **Terminal** and **Automations**. Preference dropdowns save **as soon as you change them**; there is no Save button. Sign-in, key, location, update and backup settings act when you click their buttons.

## General

### App Updates

Shows the installed version and lets you check for a newer one against the project's [GitHub Releases](https://github.com/ryanvanmass/it-toolbox/releases).

- **Check for Updates** reports *Up to date*, or that a newer version exists with a **View Release** link.
- **Include pre-release (beta) updates** also offers beta releases. Off by default.
- **Download & Install** appears on **Windows** and **macOS**. It asks you to confirm and downloads the update with a progress bar. Then the app closes, the update installs, and the new version reopens.
  - **Windows:** the installer runs. Expect a UAC prompt and a small progress window.
  - **macOS:** the downloaded `.dmg` replaces the app in place. The button only appears when you're running the installed `.app`, not a source checkout.
- **Linux:** use **View Release** and install the new package yourself.

### Appearance

**Match system** (default), **Light** or **Dark**. Match system follows the operating system's light/dark setting live; the other two force a theme. The change applies immediately, with no restart. The choice is saved in `appearance.txt` and included in [config backups](#backup--restore). The theme has been checked with offscreen screenshots on Linux, **not yet on real Windows or macOS**.

### Manual Connections

**Group manual connections by type (RDP, SSH, SFTP, FTP)**: off by default. When on, Connection Manager's **Manual** list shows one expanded folder per type, sorted, with the connections inside keeping their saved order. It applies immediately. Right-clicking a type folder gives the same **Manage Connections…** menu as the **Manual** root, and search still finds the folder of a matching connection. Saved as `group_manual_connections_by_type.txt` (included in config backups).

### Modules

A checkbox for each optional module: **Connection Manager**, **Shell Launcher**, **Cloud Storage**, **General Tools** and **Identity Management**. Untick one to hide it from the sidebar. Settings itself can't be hidden, so you can always turn a module back on.

Changes apply **after you restart IT Toolbox**; the section says *Restart IT Toolbox to apply* once you've changed something. A hidden module isn't loaded at all, so it also skips its startup work (for example the gcloud or rclone checks). The choice is saved in `disabled_modules.json` and included in [config backups](#backup--restore).

### Double-Click Action

What double-clicking a **GCP VM** does when the app can't tell its OS from the boot disk: **Ask each time** (default), **RDP** or **SSH**. It doesn't affect VMs with a detected OS, manual connections (they use their own kind) or QEMU VMs (always SPICE).

### Backup & Restore

Saves the app's configuration to a zip, or restores it from one, for moving to a new machine or keeping a copy.

- **Back Up Config…** writes `it-toolbox-config-<date>.zip` with your connections, hosts, overrides, preferences and saved secrets.
- **Restore Config…** checks the zip is a valid backup before changing anything, asks you to confirm, then **replaces** your current config with the backup's (settings that weren't in the backup are removed, not merged). Your current config is saved to a safety zip first, and the status line says where. **Restart IT Toolbox** afterwards to apply it.

Saved passwords and the JumpCloud API key stay **encrypted to your SSH key** inside the backup, so on another machine they only work if that machine has the same SSH key. Otherwise re-enter them. rclone remotes (they live in rclone's own config) and downloaded tools (rclone, FreeRDP DLLs, the WSL distro) aren't included.

## Integrations

Each section reports whether the tool is set up.

### rclone

Whether `rclone` was found and where. **Set/Change rclone Location…** points the app at a specific binary, **Use rclone from PATH** clears that override, and **Download rclone…** fetches the current build for your platform from `downloads.rclone.org` and uses it. Needed by [Cloud Storage](Cloud-Storage).

### gcloud

Whether the gcloud CLI is installed and which account is signed in. **Sign In…** starts the browser sign-in; **Sign Out** revokes it. **This is the only place to sign in to Google Cloud.** Connection Manager and Identity Management react immediately (the GCP tree appears or clears) with no restart.

The section also shows the installed gcloud version and an **Update gcloud** button. It runs `gcloud components update` in the background (it can take minutes, and shows the time elapsed) and reports the new version, or *already up to date*. If gcloud came from a package manager (dnf, apt, snap, Homebrew), it can't update itself, so the section shows the package-manager command to run instead. On Windows, an all-users install under `Program Files` may need the app run as administrator; otherwise you get *Couldn't update gcloud: …* with gcloud's message. See [Getting Started](Getting-Started#sign-in-to-google-cloud).

### GCP SSH Key

The public key that **Connection Manager → Upload Public Key…** pre-fills. It shows where the key came from: by default `~/.ssh/id_ed25519.pub` or `~/.ssh/id_rsa.pub`. **Set Key…** / **Change Key…** picks a different file and **Use Default (~/.ssh)** reverts.

### JumpCloud

Whether an API key is configured, with **Set/Change JumpCloud API Key…** (which includes a **Test Connection** button). Needed by [Identity Management](Identity-Management).

### QEMU / libvirt

Whether `virsh` was found (needed for the QEMU root) and whether `virt-install` was found (needed for *Deploy VM…*), with install hints such as `sudo apt install libvirt-clients` / `virtinst` or `sudo dnf install libvirt-client` / `virt-install`. On **Windows** it instead says whether QEMU is available through the Linux tools below. On macOS it says *Not applicable on this platform*. See [QEMU and SPICE](QEMU-and-SPICE).

### Linux tools (WSL)

**Windows only.** QEMU/libvirt, Deploy VM and the embedded SPICE console run inside a small Linux distro (named `it-toolbox`) that the app installs and manages under WSL2. This section sets it up:

| Button | What it does |
|---|---|
| **Install WSL…** | Shown if WSL itself is missing. Asks first, then installs WSL; this needs administrator access and usually a restart. |
| **Set Up Linux Tools** | Downloads the distro (about 80 MB, from this project's GitHub releases, checked against its published SHA-256) and imports it. |
| **Update Linux Tools** | Shown when an app update needs a newer distro. Features that use it are unavailable until you click it. |
| **Check Tools** | Runs each tool's check inside the distro, including the app ↔ WSL helper connection, and lists the results. |
| **Copy SSH Keys into WSL** | Copies `%USERPROFILE%\.ssh\id_*` and `known_hosts` into the distro so `qemu+ssh://` hosts work. This also happens at setup and each time the app starts. |
| **Remove Linux Tools** | Unregisters the distro. It holds nothing that isn't regenerated, so removing and setting up again is a safe reset. |

On Linux and macOS it says *Not applicable on this platform*. See [QEMU and SPICE on Windows](QEMU-and-SPICE#windows).

### GL.iNet

Whether `python-glinet` is installed. It is **not bundled** (GPLv3), and the section explains how to install it. See [GL.iNet Dashboard](GL.iNet-Dashboard).

## Remote Desktop

### RDP Display

The resolution requested for embedded RDP sessions: **Match window size** (default), 1280 × 720, 1920 × 1080, 2560 × 1440 or 3840 × 2160.

- *Match window size* resizes the remote desktop as you resize the tab, which is convenient but can redraw slowly on a slow link.
- A **fixed size** is requested once at connect and never changes; the picture is scaled to fit the tab, keeping its aspect ratio (any spare space shows as bars).

### RemoteFX graphics pipeline

An opt-in checkbox next to **RDP Display**. It turns on the RDP graphics pipeline (rdpgfx with the progressive RemoteFX codec). It is **off by default** because against an xrdp test server it used several times the bandwidth and about 30% more CPU. Windows servers may behave differently, so the toggle exists to compare. It has only been tried against xrdp on Linux.

### Draw sessions with the GPU

On by default. Embedded RDP sessions are uploaded to the graphics card and drawn there, with scaling and letterbox bars done by the GPU (Metal on macOS, Direct3D 11 on Windows, OpenGL on Linux). Machines without a real GPU (software renderers such as llvmpipe, WARP or SwiftShader) keep the older CPU drawing automatically, and so does a session where GPU drawing fails. If a session shows a blank or garbled picture, turn this off. Checked on Linux with a software renderer only; **real GPUs and the Metal/Direct3D backends are not yet tried**.

### H.264 video

**Also use H.264 video when this computer can decode it**, under the RemoteFX pipeline checkbox. Off by default, and only has an effect when the graphics pipeline is on. The server is offered H.264 (AVC420/AVC444) only after the app has test-decoded a sample frame with the installed FreeRDP; if that fails, the session stays on RemoteFX. Which decoder is used is fixed when FreeRDP is built: Media Foundation on Windows, OpenH264 or FFmpeg (optionally VAAPI) on Linux, FFmpeg with VideoToolbox on macOS. Fedora's FreeRDP has software OpenH264 only. Against an xrdp test server H.264 used roughly 25–35% less bandwidth than RemoteFX but was still heavier than plain bitmaps for text-heavy work. **Hardware decoding and Windows servers are not yet tried.**

### RDP Keyboard Layout

The keyboard layout the app declares to the RDP server. **English (US)** works for most VMs, but the server needs that layout **installed** to interpret keystrokes with it. A non-English Windows image may not have it, which shows up as Shift+punctuation (for example `"` or `:`) typing the wrong character or nothing. Change this only if that happens on a specific VM. Other choices include English (UK), French, German, Spanish, Italian, Portuguese (Brazil), Dutch, Swedish and Japanese.

### FreeRDP (Windows)

Embedded RDP needs FreeRDP 3's native libraries. Windows doesn't ship them and FreeRDP publishes no official prebuilt Windows DLLs, so this section shows whether they loaded (*FreeRDP libraries loaded: embedded RDP is available*) and offers **Fetch FreeRDP DLLs**.

**What Fetch does:** it runs `fetch_freerdp_windows.ps1`, shipped inside the app (`it_toolbox/resources/scripts/` in the repository), which downloads a prebuilt DLL bundle from a URL set in that script, unpacks it to a per-user folder under `%LOCALAPPDATA%\it-toolbox\freerdp`, and sets the `IT_TOOLBOX_FREERDP_DIR` environment variable to point at it. That download is **not from GitHub**, so review the script's `Source` parameter and decide whether you're comfortable with it.

**Building your own instead:** install Visual Studio Build Tools with the C++ workload and [vcpkg](https://github.com/microsoft/vcpkg), run `vcpkg install freerdp[client]:x64-windows`, and set `IT_TOOLBOX_FREERDP_DIR` to `<vcpkg root>\installed\x64-windows\bin` (the folder containing `freerdp3.dll`, `freerdp-client3.dll` and `winpr3.dll`). The repo's `docs/windows-freerdp-setup.md` has the full walkthrough. The section shows *Not applicable on this platform* on Linux (install FreeRDP 3 from your distro instead). On macOS it becomes **FreeRDP (macOS)**; see below.

Note from the maintainers' verification: the vcpkg build of OpenSSL doesn't load its legacy provider, so NTLM fallback and some RC4-based security modes aren't available. Normal NLA authentication was confirmed to work.

### FreeRDP (macOS)

On a Mac this section only reports status; there's nothing to fetch. It says *FreeRDP libraries loaded — embedded RDP is available* or, if they're missing, asks you to run `brew install freerdp` and relaunch IT Toolbox. The app looks for Homebrew's FreeRDP 3 in `/opt/homebrew/lib` (and `/usr/local/lib`) directly, so a Finder or Dock launch finds it.

## Terminal

### Terminal Font Size

**Default**, or a fixed size of 10, 12, 14, 16, 18 or 20. Applies to **new** terminal tabs (Shell Launcher and SSH sessions); tabs already open keep the size they started with.

## Automations

A library of saved scripts you can type into an open **RDP** or **SSH** session. This is handy for commands you run on many servers.

**Managing the library:** click **Manage Automations…** and use **Add…**, **Edit…** and **Remove**. Each automation has:

- a **Name**
- a **Shell**: *Any*, *Bash*, *PowerShell* or *cmd*. This is a label that sorts the menu; the app doesn't check it against the session.
- a **Script**, typed exactly as written, one line at a time, with Enter after each line

The section shows how many automations are saved.

**Running one:** right-click the session's **tab** → **Run Automation** → pick a script, then confirm.

- Scripts that fit the tab come first: *PowerShell* and *cmd* for RDP tabs, *Bash* for SSH and terminal tabs, and *Any* for both. The rest are listed below a separator, because an SSH host can run PowerShell and an RDP host can be Linux.
- It works the same for GCP, QEMU and manual connections.

**What to expect:**

- The script is **typed as keystrokes into whatever has focus** in that session. Open the right shell or window first.
- Nothing is read back, so the app can't tell whether a command succeeded. There is no undo once it's typed.
- On RDP, keys are sent for a **US keyboard layout**. A remote **Caps Lock** flips letter case.
- A long script is typed as fast as the session accepts keys, so a slow remote desktop might drop some input.

Automations are saved in `automations.json` and included in [config backups](#backup--restore). They have been tested against a real local shell, but **not yet against a live RDP or SSH host**. See [Known Limitations](Known-Limitations).

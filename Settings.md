# Settings

Settings is one page with four categories, listed under **Settings** in the sidebar: **General**, **Integrations**, **Remote Desktop** and **Terminal**. Preference dropdowns save **as soon as you change them**; there is no Save button. Sign-in, key and location settings act when you click their buttons.

## General

### App Updates

Shows the installed version and lets you check for a newer one against the project's [GitHub Releases](https://github.com/ryanvanmass/it-toolbox/releases).

- **Check for Updates** reports *Up to date*, or that a newer version exists with a **View Release** link.
- **Include pre-release (beta) updates** also offers beta releases. Off by default.
- **Download & Install** appears on **Windows** only. It asks you to confirm, downloads the installer with a progress bar, then the app closes and the installer runs (expect a UAC prompt and a small progress window) and relaunches the new version. On Linux, use **View Release** and install the new package yourself.

### Double-Click Action

What double-clicking a **GCP VM** does when the app can't tell its OS from the boot disk: **Ask each time** (default), **RDP** or **SSH**. It doesn't affect VMs with a detected OS, manual connections (they use their own kind) or QEMU VMs (always SPICE).

## Integrations

Each section reports whether the tool is set up.

### rclone

Whether `rclone` was found and where. **Set/Change rclone Location…** points the app at a specific binary, **Use rclone from PATH** clears that override, and **Download rclone…** fetches the current build for your platform from `downloads.rclone.org` and uses it. Needed by [Cloud Storage](Cloud-Storage).

### gcloud

Whether the gcloud CLI is installed and which account is signed in. **Sign In…** starts the browser sign-in; **Sign Out** revokes it. **This is the only place to sign in to Google Cloud.** Connection Manager reacts immediately (the GCP tree appears or clears) with no restart. See [Getting Started](Getting-Started#sign-in-to-google-cloud).

### GCP SSH Key

The public key that **Connection Manager → Upload Public Key…** pre-fills. It shows where the key came from: by default `~/.ssh/id_ed25519.pub` or `~/.ssh/id_rsa.pub`. **Set Key…** / **Change Key…** picks a different file and **Use Default (~/.ssh)** reverts.

### JumpCloud

Whether an API key is configured, with **Set/Change JumpCloud API Key…** (which includes a **Test Connection** button). Needed by [Identity Management](Identity-Management).

### QEMU / libvirt

Whether `virsh` was found (needed for the QEMU root) and whether `virt-install` was found (needed for *Deploy VM…*), with install hints such as `sudo apt install libvirt-clients` / `virtinst` or `sudo dnf install libvirt-client` / `virt-install`. On anything other than Linux this section just says *Not applicable on this platform* (the QEMU root in Connection Manager still appears anywhere `virsh` is found on the PATH). See [QEMU and SPICE](QEMU-and-SPICE).

### GL.iNet

Whether `python-glinet` is installed. It is **not bundled** (GPLv3), and the section explains how to install it. See [GL.iNet Dashboard](GL.iNet-Dashboard).

## Remote Desktop

### RDP Display

The resolution requested for embedded RDP sessions: **Match window size** (default), 1280 × 720, 1920 × 1080, 2560 × 1440 or 3840 × 2160.

- *Match window size* resizes the remote desktop as you resize the tab, which is convenient but can redraw slowly on a slow link.
- A **fixed size** is requested once at connect and never changes; the picture is scaled to fit the tab, keeping its aspect ratio (any spare space shows as bars).

### RDP Keyboard Layout

The keyboard layout the app declares to the RDP server. **English (US)** works for most VMs, but the server needs that layout **installed** to interpret keystrokes with it. A non-English Windows image may not have it, which shows up as Shift+punctuation (for example `"` or `:`) typing the wrong character or nothing. Change this only if that happens on a specific VM. Other choices include English (UK), French, German, Spanish, Italian, Portuguese (Brazil), Dutch, Swedish and Japanese.

### FreeRDP (Windows)

Embedded RDP needs FreeRDP 3's native libraries. Windows doesn't ship them and FreeRDP publishes no official prebuilt Windows DLLs, so this section shows whether they loaded (*FreeRDP libraries loaded: embedded RDP is available*) and offers **Fetch FreeRDP DLLs**.

**What Fetch does:** it runs the repository's `scripts/fetch_freerdp_windows.ps1`, which downloads a prebuilt DLL bundle from a URL set in that script, unpacks it to a per-user folder under `%LOCALAPPDATA%\it-toolbox\freerdp`, and sets the `IT_TOOLBOX_FREERDP_DIR` environment variable to point at it. That download is **not from GitHub**, so review the script's `Source` parameter and decide whether you're comfortable with it.

**Building your own instead:** install Visual Studio Build Tools with the C++ workload and [vcpkg](https://github.com/microsoft/vcpkg), run `vcpkg install freerdp[client]:x64-windows`, and set `IT_TOOLBOX_FREERDP_DIR` to `<vcpkg root>\installed\x64-windows\bin` (the folder containing `freerdp3.dll`, `freerdp-client3.dll` and `winpr3.dll`). The repo's `docs/windows-freerdp-setup.md` has the full walkthrough. The section shows *Not applicable on this platform* on Linux and macOS (install FreeRDP 3 from your distro instead).

Note from the maintainers' verification: the vcpkg build of OpenSSL doesn't load its legacy provider, so NTLM fallback and some RC4-based security modes aren't available. Normal NLA authentication was confirmed to work.

## Terminal

### Terminal Font Size

**Default**, or a fixed size of 10, 12, 14, 16, 18 or 20. Applies to **new** terminal tabs (Shell Launcher and SSH sessions); tabs already open keep the size they started with.

# Installation

Pick the route that matches your platform. Every module except Connection Manager's GCP tree works without a Google account; several modules need an extra tool installed (see [Optional tools](#optional-tools)).

## Linux (packages)

Download the `.deb` or `.rpm` from the [latest release](https://github.com/ryanvanmass/it-toolbox/releases/latest) and install it:

```bash
sudo dpkg -i it-toolbox_*.deb      # Debian / Ubuntu
sudo rpm -i it-toolbox-*.rpm       # Fedora
```

- The package bundles its own virtual environment (under `/usr/share/it-toolbox/venv`), so you don't need to install Python libraries yourself.
- It **does** depend on your distro's `python3`, pinned to the exact minor version it was built with. Currently the `.deb` is built for **Ubuntu 24.04 (Python 3.12)** and the `.rpm` for **Fedora 44 (Python 3.14)**. On a distro release with a different Python it will not install (or, if forced, fails at launch with `ModuleNotFoundError: No module named 'it_toolbox'`). Run from source instead. See below.
- Only **amd64** packages are published.
- Launch it from your application menu ("IT Toolbox"), or run `it-toolbox`.

## Windows (installer)

1. Download `it-toolbox-X.Y.Z-setup.exe` from the [latest release](https://github.com/ryanvanmass/it-toolbox/releases/latest).
2. Run it and accept the UAC prompt (it installs to `C:\Program Files\IT Toolbox`).
3. Launch **IT Toolbox** from the Start Menu.

The installer bundles Python and every dependency. Your settings live outside the install folder, so updating or reinstalling never touches them.

**QEMU/libvirt and SPICE on Windows** need a one-time setup in **Settings → Integrations → Linux tools (WSL)**. See [QEMU and SPICE](QEMU-and-SPICE#windows).

**Embedded RDP on Windows** also needs the FreeRDP 3 DLLs. In the app, open **Settings → Remote Desktop → FreeRDP (Windows)** and click **Fetch FreeRDP DLLs**. See [Settings](Settings#freerdp-windows) for what that does and how to build the DLLs yourself instead.

## macOS (.dmg)

Apple Silicon (M-series) Macs only. There is no Intel build.

1. Download `IT-Toolbox-X.Y.Z-arm64.dmg` from the [latest release](https://github.com/ryanvanmass/it-toolbox/releases/latest).
2. Open it and drag **IT Toolbox** onto **Applications**.
3. **First launch:** the app is ad-hoc signed, not signed with an Apple Developer ID or notarized, so macOS blocks a browser-downloaded copy the first time. **Right-click** IT Toolbox in Applications, choose **Open**, then **Open** again. On macOS 15 and later, if there's no Open button, go to **System Settings → Privacy & Security** and click **Open Anyway**. Alternatively, clear the download's quarantine flag in Terminal:
   ```bash
   xattr -dr com.apple.quarantine "/Applications/IT Toolbox.app"
   ```
   You only need to do this once. Updates installed from inside the app aren't blocked.

The app bundles its own Python and every dependency. When opened from Finder or the Dock, it picks up your login shell's `PATH`, so tools installed with Homebrew (`gcloud`, `rclone`, FreeRDP) are found.

**Embedded RDP on macOS** needs FreeRDP 3 from [Homebrew](https://brew.sh):

```bash
brew install freerdp
```

Then relaunch IT Toolbox. **Settings → Remote Desktop → FreeRDP (macOS)** shows whether it was found. Without it, everything else works and RDP shows as unavailable.

SSH sessions open in the app's embedded terminal, just as they do on the other platforms. QEMU/libvirt and the SPICE console aren't available on macOS.

## From source (any platform)

Requires **Python 3.11 or newer**.

```bash
git clone https://github.com/ryanvanmass/it-toolbox.git
cd it-toolbox
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -e ".[dev]"
python -m it_toolbox
```

Use `pip install -e .` if you don't need the test tools. This is also the way to run it on an Intel Mac.

If you want the embedded SPICE console on Linux, create the venv with `python -m venv --system-site-packages .venv` (see [QEMU and SPICE](QEMU-and-SPICE#requirements)).

## Optional tools

None of these are needed to start the app. Each unlocks a feature, and **Settings → Integrations** shows whether the app can find it.

| Tool | Unlocks | Get it |
|---|---|---|
| **gcloud CLI** | Signing in to Google Cloud, and everything under the GCP tree | [cloud.google.com/sdk/docs/install](https://cloud.google.com/sdk/docs/install) |
| **rclone** | The whole [Cloud Storage](Cloud-Storage) module | [rclone.org/downloads](https://rclone.org/downloads/) (or set its location in the app) |
| **libvirt / `virsh`** | The QEMU root in Connection Manager | Linux: your distro's `libvirt-client`. Windows: Settings → Linux tools (WSL) |
| **`virt-install`** | "Deploy VM…" on QEMU hosts | your distro's `virt-install` |
| **FUSE layer** | **Mount Locally** in Cloud Storage | Linux: `fuse3`. macOS: macFUSE or FUSE-T. Windows: [WinFsp](https://winfsp.dev/rel/) |
| **WSL2** | QEMU/libvirt and SPICE on Windows | Settings → Linux tools (WSL) → **Install WSL…** |
| **spice-gtk + PyGObject** | Embedded SPICE console (Linux; on Windows it's inside the Linux tools) | Fedora: `python3-gobject` + `spice-glib`. Debian/Ubuntu: `python3-gi` + `gir1.2-spiceclientglib-2.0` |
| **FreeRDP 3** | Embedded RDP | Linux: your distro's `freerdp` 3.x package. macOS: `brew install freerdp`. Windows: see above |
| **python-glinet** | The [GL.iNet Dashboard](GL.iNet-Dashboard) | `pip install python-glinet` (see the licensing note on that page) |

> **Packaged installs and extras.** Anything you `pip install` into the app's bundled Python (for example `python-glinet`) lives inside the install folder. On Windows the installer wipes that folder on every update, and a new Linux package replaces its venv, so plan to reinstall such extras after updating.

## Updating

- **Windows:** **Settings → General → App Updates → Check for Updates**, then **Download & Install**. The app closes, the installer runs (you'll see a small progress window), and the new version launches on its own.
- **macOS:** the same **Check for Updates** → **Download & Install** as Windows. The app downloads the new `.dmg`, closes, swaps itself for the new version in place, and reopens. This only works when you're running the `.app`, not from source.
- **Linux:** Settings will tell you an update exists and link to the release; download and install the new package yourself.
- **From source:** `git pull` and `pip install -e .` again.

Tick **Include pre-release (beta) updates** if you want to be offered betas.

## Uninstalling

- **Linux:** `sudo dpkg -r it-toolbox` or `sudo rpm -e it-toolbox`.
- **Windows:** Apps & features → IT Toolbox. This also removes the app's `it-toolbox` WSL distro, if you set one up.
- **macOS:** drag **IT Toolbox** from Applications to the Trash.

None of these remove your settings (use **Settings → General → Backup & Restore** first if you want a copy); delete the data folder yourself if you want them gone ([Security and Data](Security-and-Data#where-your-data-lives) lists where).

# Troubleshooting

Start with **Settings → Integrations**. It reports whether each external tool (rclone, gcloud, `virsh`, `virt-install`, `python-glinet`, and on Windows the Linux tools) was found, and it's the quickest way to see why a feature is missing. Note that the app generally looks for tools **when it starts**, so after installing one, restart IT Toolbox.

## Connection Manager

### There is no GCP root in the tree
- **Not signed in.** Sign in at **Settings → Integrations → gcloud → Sign In…**. The main screen has no sign-in button. If Settings says *gcloud CLI not found*, install the CLI ([Installation](Installation#optional-tools)) and relaunch.
- **A sign-in error dialog ("gcloud auth failed")** shows gcloud's own message. Try `gcloud auth login` in a terminal to see the same error with more context.
- **You're signed in but see no projects.** The tree only shows projects you selected. Right-click the **GCP** root → **Select Projects…**. If you dismissed the first-run selection dialog, none are selected.

### The QEMU or GL.iNet root is missing
- **QEMU** appears only when `virsh` is on your PATH (install `libvirt-client` / `libvirt-clients`, then restart the app). On Windows, it appears once the [Linux tools](Settings#linux-tools-wsl) are set up and up to date.
- **GL.iNet** appears only when `python-glinet` is installed in the app's Python environment (`pip install python-glinet`). On a packaged install you'll need to redo this after each update ([Installation](Installation#optional-tools)).

### "RDP unavailable"
The embedded RDP client couldn't load FreeRDP's native libraries.
- **Linux:** install your distro's FreeRDP 3 package (the error text asks *"Is the freerdp/libfreerdp3 package installed?"*).
- **macOS:** `brew install freerdp`, then quit and reopen IT Toolbox. See [Settings](Settings#freerdp-macos).
- **Windows:** **Settings → Remote Desktop → FreeRDP (Windows) → Fetch FreeRDP DLLs**, or build them yourself and set `IT_TOOLBOX_FREERDP_DIR`. See [Settings](Settings#freerdp-windows). The error lists every DLL name it tried.
- **"Fetch script not found at C:\Program Files\IT Toolbox\Lib\scripts\…":** a bug in installed Windows builds up to v0.3.8 (the script wasn't shipped with the app). Fixed in the v0.3.9 betas; update.

### RDP connection fails right away, or a GCP RDP tab shows an error
- A refused IAP tunnel now fails within about a second and says why, for example *IAP tunnel refused (4003: failed to connect to backend)* with a hint. The usual fixes are a firewall rule allowing Google's IAP range `35.235.240.0/20`, the IAM permission to use IAP tunnels, and the right VM and project. Network errors give up after about 30 seconds instead of retrying silently.
- A session that ends before the desktop appears is reported as a failed connection, with FreeRDP's last error when there is one.
- *RDP Connection Failed: TypeError: this function takes 2 arguments (3 given)* on Windows was a bug in v0.3.11; it is fixed. The fix has been tested on Linux and against the real IAP relay but **not yet on a real Windows machine**.

### RDP uses a lot of CPU or looks slow
Session updates are now paced to about 60 frames a second, and a hidden RDP tab does no drawing work. If a particular server still feels slow, try [Settings → RemoteFX graphics pipeline](Settings#remotefx-graphics-pipeline) (off by default; it can use more bandwidth and CPU on xrdp).

### RDP looks wrong or types the wrong characters
- **Wrong symbols** (Shift+punctuation such as `"` or `:` typing the wrong character or nothing): change [Settings → RDP Keyboard Layout](Settings#rdp-keyboard-layout) to a layout the VM actually has.
- **Desktop didn't resize:** right-click the RDP tab → **Refresh Resolution**.
- **Slow redraw when resizing:** set a fixed resolution in [Settings → RDP Display](Settings#rdp-display).
- **You need the password:** for Windows VMs in GCP, right-click → **Set Password…**. It shows the new username once (the password is masked, with a **Copy Password** button) and saves the login for that VM, so later RDP connections sign in automatically ([details](Connection-Manager#saved-rdp-credentials)).
- **It still asks for the password even though I saved one:** the saved password couldn't be decrypted, and the app falls back to the prompt without saying why. The usual causes are that your **SSH key is passphrase-protected** (the app doesn't ask for the passphrase for RDP passwords), the key was replaced since you saved it, or there's no SSH key in `~/.ssh`. Re-save it under **RDP Credentials…** after fixing the key, or use a key without a passphrase.
- **"Couldn't save it as this VM's RDP login":** *Set Password…* worked, but the app couldn't store the login, usually because there's no SSH key to encrypt it with. The password is still available in that dialog (masked): click **Copy Password** before closing it, because it can't be shown again.

### SSH to a GCP Linux VM is refused
Your key probably isn't authorised on that VM. Right-click → **Upload Public Key…** and use the same username the app will connect with (the default username is set by right-clicking *Connection Manager* → *Set Default Username…*). Check which public key is being offered under [Settings → GCP SSH Key](Settings#gcp-ssh-key).

### An instance action failed
Power actions, **Set Password…** and **Upload Public Key…** show Google's error text in an *Instance action failed* dialog. It's usually a missing IAM permission on the project, or (for tunnels) a firewall that doesn't allow Google's IAP range. See [Connection Manager](Connection-Manager#how-gcp-connections-work).

### Set Password… fails or hangs (GCP Windows VMs)
- **`404 … /resetWindowsPassword`:** an old build called an API that doesn't exist. Update to a version with the fix ([details](Connection-Manager#windows-password-reset)).
- **"…is TERMINATED / not running. Start it first":** the reset is carried out by an agent inside the running VM, so start the VM (**Turn On**) and try again.
- **"…didn't answer within 180 seconds":** the Google guest agent isn't responding. Check the VM has finished booting and the Google guest environment is installed and running.
- **"…guest agent couldn't reset the password: …":** that's the agent's own message (for example an account name Windows rejects).
- **A `403`:** your account can't edit the VM's metadata or read its serial port output.

### QEMU / SPICE
- **"Connect via SPICE" is not offered:** PyGObject and the SPICE client library aren't visible to Python. Install the system packages and, when running from source, create the venv with `--system-site-packages` ([QEMU and SPICE](QEMU-and-SPICE#requirements)).
- **"No SPICE port available":** the VM was created with VNC graphics. Right-click → **Configure…** → **Display** and switch it to SPICE, then restart the VM.
- **SFTP can't find the guest:** right-click the VM → **Set IP Address…** ([details](QEMU-and-SPICE#guest-ip-discovery-for-sftp)).

### QEMU / SPICE on Windows (Linux tools)
- **Something in *Check Tools* fails:** click **Remove Linux Tools**, then **Set Up Linux Tools** again. The distro holds nothing that isn't regenerated, so this is a safe reset.
- **`qemu+ssh://` authentication fails, but works from Windows:** the distro has its own `~/.ssh`. Click **Copy SSH Keys into WSL**. Keys that only live in the Windows ssh-agent aren't copied, so the key needs to exist as a file in `%USERPROFILE%\.ssh`.
- **The SPICE tab says the helper didn't start or couldn't connect:** the console runs in a helper inside the distro on `127.0.0.1` and relies on WSL2's localhost forwarding (on by default; mirrored networking also works). Check `%USERPROFILE%\.wslconfig` hasn't turned `localhostForwarding` off.
- **The first QEMU action after a reboot is slow:** the distro is starting (a few seconds).
- **Poke at it by hand:** `wsl -d it-toolbox` opens a shell in it, where `virsh -c qemu+ssh://user@host/system list --all` should match what the QEMU tree shows.

### SFTP and host keys
- **"Host key not yet trusted":** expected on first connect; verify the SHA256 fingerprint and accept.
- **"Host key doesn't match":** the server's key changed. If that's expected (reinstall, new server on the same address), remove its old line from `~/.ssh/known_hosts` and reconnect. The app deliberately gives no one-click override.

## Other modules

- **Cloud Storage shows no remotes / "rclone not found":** install rclone or set its location ([Cloud Storage](Cloud-Storage#requirement)).
- **"Can't mount remote: Mounting needs FUSE / macFUSE or FUSE-T / WinFsp":** install the FUSE layer named in the message ([Cloud Storage](Cloud-Storage#mount-a-remote-locally)), then try again.
- **Unmount takes a while, or the remote says *finishing uploads…*:** files you saved are still uploading; unmounting waits for them so nothing is lost.
- **"Couldn't update gcloud" or a package-manager command instead of an update:** gcloud installed by dnf/apt/snap/Homebrew can't update itself; run the command Settings shows. On Windows, an all-users install may need the app run as administrator.
- **Identity Management shows *Unauthorized* or a 401:** the JumpCloud API key is wrong or API access isn't enabled for your account. Use **Test Connection** in the key dialog.
- **Identity Management fields are blank:** some JumpCloud field names are still unverified against a live org ([Identity Management](Identity-Management#verification-status)).
- **Identity Management has no GCP projects:** sign in at **Settings → Integrations → gcloud**. An error on one project usually means your account can't read that project's IAM policy.
- **A shell doesn't show in Shell Launcher:** use **Refresh**. On Windows, discovery hasn't been confirmed on real machines ([Shell Launcher](Shell-Launcher#verification-status)).

## Installing and updating

### Linux
- **Won't install / fails at launch with `ModuleNotFoundError: No module named 'it_toolbox'`:** the package is built against one specific system Python (`.deb`: Ubuntu 24.04's 3.12; `.rpm`: Fedora 44's 3.14). On any other Python, run from source instead ([Installation](Installation#from-source-any-platform)).

### macOS
- **"IT Toolbox can't be opened", "Apple could not verify…" or "…is damaged":** this is macOS's first-launch block on an app that isn't notarized. Right-click the app → **Open**, or use **System Settings → Privacy & Security → Open Anyway**, or run `xattr -dr com.apple.quarantine "/Applications/IT Toolbox.app"`. See [Installation](Installation#macos-dmg).
- **"You can't open the application… not supported on this Mac":** the `.dmg` is Apple Silicon only. On an Intel Mac, run from source ([Installation](Installation#from-source-any-platform)).
- **gcloud, rclone or FreeRDP is installed but the app says it's missing:** the app reads your login shell's `PATH` at launch. Make sure the tool is on the `PATH` in a new Terminal window, then quit and reopen IT Toolbox. Alternatively, set rclone's location in [Settings](Settings#rclone).

### Windows
These are problems that were found and fixed during the 0.3 series. Current releases shouldn't show them, but if you're on an old build, or see something similar:

- **"Fatal Error in Launcher … Unable to create process using …pythonw.exe":** an old installer baked in a build-machine path. Fixed in 0.3.0-beta.3; install a newer version.
- **Generic window icon:** fixed in beta.5.
- **Settings still shows the old version after updating:** fixed in beta.6 (old installs left two versions' metadata side by side). To check yourself:
  ```powershell
  Get-ChildItem -Recurse -Filter "it_toolbox-*.dist-info" "C:\Program Files\IT Toolbox"
  & "C:\Program Files\IT Toolbox\python.exe" -c "from importlib import metadata; print(metadata.version('it-toolbox'))"
  ```
  There should be only one `dist-info` folder.
- **The app closed for an update and never came back:** fixed in beta.8, but only if the app that *starts* the update is beta.8 or newer. Updating **from** beta.6 or beta.7 still runs their old code, so install the newer version manually once.
- **A brief moment with no window during an update:** normal. The app has to quit so the installer can replace its files; a small installer progress window appears, then the new version starts.
- **A just-published beta isn't offered:** GitHub's release list isn't always newest-first right after a publish. Fixed in beta.10 by comparing versions rather than trusting list order.
- **The app doesn't launch at all when FreeRDP's DLLs are missing:** fixed in v0.3.9-beta.1 (the app now starts and just reports RDP as unavailable).
- **A console window flashes when using Cloud Storage (or gcloud, QEMU, Shell Launcher discovery):** fixed in the v0.3.9 betas; background command-line calls no longer open a window.

## Collecting debug logs

Set `IT_TOOLBOX_LOG_LEVEL=DEBUG` before launching.

**Linux / macOS**
```bash
IT_TOOLBOX_LOG_LEVEL=DEBUG it-toolbox 2>&1 | tee ~/it-toolbox-debug.log
```

**Windows (PowerShell)**: use `python.exe`, not `pythonw.exe`, which has no console:
```powershell
$env:IT_TOOLBOX_LOG_LEVEL = "DEBUG"
& "C:\Program Files\IT Toolbox\python.exe" -m it_toolbox 2>&1 | Tee-Object -FilePath "$env:TEMP\it-toolbox-debug.log"
```

Logging only works when you launch from a terminal; a Start Menu or desktop shortcut has nowhere to send it. `INFO` and `WARNING` are also accepted.

> **Treat debug logs as sensitive.** At `DEBUG` level the embedded RDP client logs **every key it sends**, as a scancode and, for some keys, as the literal character (that's how symbol and keyboard-layout bugs get diagnosed), so a log from a session where you typed a password can contain it. Read the log and redact it before posting it anywhere public.

When you file a bug, trim the log to the relevant part. It gets very large during an active RDP or SSH session.

Report problems at [github.com/ryanvanmass/it-toolbox/issues](https://github.com/ryanvanmass/it-toolbox/issues).

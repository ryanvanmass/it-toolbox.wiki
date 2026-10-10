# Connection Manager

Connection Manager is the module for reaching machines. Its sidebar tree groups everything into independent **connection families**, and each family only appears when it can be used:

| Root | Shows | Appears when |
|---|---|---|
| **GCP** | Your Google Cloud projects → VMs and Buckets | you're signed in to gcloud (see [Getting Started](Getting-Started#sign-in-to-google-cloud)) |
| **QEMU** | libvirt hosts and their VMs | `virsh` is installed (on Windows: the Linux tools are set up). See [QEMU and SPICE](QEMU-and-SPICE) |
| **Manual** | Hosts you registered yourself | always. See [Manual Connections and SFTP](Manual-Connections-and-SFTP) |
| **GL.iNet** | GL.iNet routers you registered | `python-glinet` is installed. See [GL.iNet Dashboard](GL.iNet-Dashboard) |

This page covers the **GCP** family and the sessions every family shares.

## Filtering the tree

The **Filter connections…** box above the tree narrows it as you type (case-insensitive, matching any part of a name). A project or host stays visible when anything under it matches, and when a project or host's own name matches, everything under it is shown. Clear the box to get the full tree back.

## How GCP connections work

Connections to Compute Engine VMs are tunneled through **Identity-Aware Proxy (IAP)**, so the VMs need no public IP and you need no VPN. The app implements the IAP tunnel protocol itself, so tunneling doesn't shell out to `gcloud compute start-iap-tunnel`. The gcloud CLI is still what you sign in with and what supplies the credentials.

> **Prerequisites on the Google Cloud side** (general IAP requirements, not specific to this app): your account needs permission to use IAP TCP forwarding (for example the *IAP-secured Tunnel User* role), and the VM's firewall must allow ingress from Google's IAP range (`35.235.240.0/20`) on the ports you use (22 for SSH/SFTP, 3389 for RDP).

## The GCP tree

**GCP → project → VMs / Buckets.**

- Only the projects you selected are shown. Change them from the **GCP** root's right-click menu → **Select Projects…**.
- Each project's VMs and buckets load in the background. A project with no buckets simply hides its *Buckets* node.
- Data refreshes automatically every 30 minutes. Right-click a project → **Refresh** when you need it sooner.
- Right-click a project → **Open in GCP Console** opens that project's dashboard in the Google Cloud Console, in your default browser.
- The GCP root's menu also has **Sign out**. (Signing in is done in [Settings](Settings#gcloud).)

## Connecting to a VM

**Double-click** a VM:

- Windows VM → RDP. Linux VM → SSH. The app reads the OS from the VM's boot disk.
- If it can't tell, it uses **Settings → General → Double-Click Action** (*Ask each time*, *RDP*, or *SSH*).

**Right-click** a VM for everything:

| Action | Notes |
|---|---|
| **Connect via RDP** | Embedded RDP client in a session tab. Signs in with this VM's saved RDP credentials if it has them (see **RDP Credentials…** below); otherwise it prompts for the password, and what you type there is not saved. |
| **Connect via SSH** | Embedded terminal in a session tab. |
| **Connect via SFTP** | Opens the [two-pane file client](Manual-Connections-and-SFTP#the-sftpftp-client) over the same IAP tunnel. |
| **Turn On / Turn Off / Force Shutdown…** | Sends the request to Compute Engine; the tree then refreshes to show the transitional state. |
| **Set Password…** | Windows VMs. Creates or resets a local Windows account and shows the new username **once** with the password **masked** and a **Copy Password** button, and **saves the login as this VM's RDP credentials** so Connect via RDP signs in automatically. It works by asking the Google guest agent inside the VM, so it can take a minute or more (progress shows in the status bar). See [Windows password reset](#windows-password-reset). |
| **RDP Credentials…** | Set or clear the username and password Connect via RDP uses for **this VM**. See [Saved RDP credentials](#saved-rdp-credentials). |
| **Upload Public Key…** | Linux VMs. Adds your SSH public key to the VM's instance metadata for a username you choose, preserving any other keys already there. |

**Set Password…** appears for every VM except known-Linux ones, and **Upload Public Key…** for every VM except known-Windows ones. If the OS couldn't be detected, you get both.

### Windows password reset

**Set Password…** does what `gcloud compute reset-windows-password` does: it puts a one-time request (the account name and a throwaway public key, valid for five minutes) into the VM's `windows-keys` metadata, the **Google guest agent** inside the VM creates or resets the account and returns the new password encrypted to that key, and the app decrypts it. The private key never leaves the app. To work:

- The VM must be **running**.
- The **Google guest environment** must be installed and healthy in the Windows guest (it is on Google's Windows images).
- Your account needs permission to **edit instance metadata** and to **read serial port output**.

If the VM doesn't answer within three minutes the app says so. Other people's pending requests in the same metadata are left alone.

> Builds before this was fixed always failed with a `404` on `…/resetWindowsPassword`, because the app called an API that doesn't exist. If you see that error, update.

### Saved RDP credentials

Each VM can remember its own RDP login, so **Connect via RDP** signs in without asking. There are two ways it gets set:

- **Automatically**, after a successful **Set Password…**: the new username and password are saved for that VM. The result dialog says so. The password is **never printed**: it shows as a row of dots, and **Copy Password** puts the real one on your clipboard (the button reads "Copied ✓" briefly). There is no "show" option, so copy it and paste it where you need it, and remember the clipboard keeps it until you copy something else. (If saving fails, for example because you have no SSH key, the dialog still gives you the masked, copyable password, with a note that it wasn't saved.)
- **By hand**, with **RDP Credentials…**: enter a username and, optionally, a password. Leave the password blank to be prompted each time. If you already have a saved password, leaving it blank keeps it, **unless you change the username**, in which case the old password is dropped because it belonged to the old account. **Clear Saved Credentials** removes everything for that VM.

Details:

- Saved logins are **per VM** (project, zone and name) and apply to **RDP only**; SSH and SFTP are unaffected.
- The password is stored **encrypted to your SSH key**, never as plain text ([Security and Data](Security-and-Data#what-is-encrypted)).
- If the saved password can't be decrypted (no SSH key, the key was replaced, or your SSH key is **passphrase-protected**), the app quietly falls back to the normal password prompt. It won't ask for your key's passphrase for this.
- A saved **username** is used even without a saved password, and the prompt then asks only for the password.

### SSH details

- The username comes from **Default Username** (right-click *Connection Manager* in the sidebar → *Set Default Username…*), unless you've granted access under a different name via *Upload Public Key…*, in which case that name is remembered for that VM.
- **Upload Public Key…** pre-fills your public key. By default it looks for `~/.ssh/id_ed25519.pub` or `~/.ssh/id_rsa.pub`; pick a different one in [Settings → GCP SSH Key](Settings#gcp-ssh-key).
- Granting access this way is permanent (it lives in the VM's metadata) until you remove it yourself in Google Cloud.

### RDP details

- The client is built into the app (via FreeRDP 3), so the remote desktop renders in the tab with mouse and keyboard input. It needs FreeRDP's native libraries: on Windows see [Settings](Settings#freerdp-windows); on Linux install your distro's FreeRDP 3 package. If they can't be loaded, choosing RDP shows an **"RDP unavailable"** message. (Older documentation mentions a fallback to `mstsc.exe` / `xfreerdp`; the current app doesn't do that.)
- **Resolution:** by default the remote desktop resizes with the tab. If that's slow over a poor connection, pick a fixed size in [Settings → RDP Display](Settings#rdp-display); the picture is then scaled to fit, keeping its aspect ratio (letterboxed).
- Right-click the RDP tab → **Refresh Resolution** if the remote desktop didn't pick up a resize.
- **Keyboard layout:** if punctuation or symbols come out wrong on the remote machine, set the layout in [Settings → RDP Keyboard Layout](Settings#rdp-keyboard-layout).
- **Clipboard:** text copied on your machine can be pasted into the remote session. Remote→local copy, and non-text or file transfer, are not supported.

## Buckets

Double-click a bucket to open a browser tab. It is **read-only**: browse folders with the breadcrumb and *Up*, double-click a file to download it, and *Refresh* to reload. There's no upload or delete here. For those, use [Cloud Storage](Cloud-Storage) with a Google Cloud Storage rclone remote.

## Sessions and tabs

- Every connection opens as a tab in the shared pane. Closing the tab ends the session and its tunnel.
- Right-click **Connection Manager** in the sidebar → **View Active Sessions…** lists everything that's open and lets you **Disconnect** any of them.
- Quitting the app closes every session it started.
- Terminal text size is a [Settings](Settings#terminal-font-size) option and applies to new tabs.
- Right-click an RDP tab → **Refresh Resolution** re-sends the window size to the remote desktop.
- Right-click an RDP or SSH tab → **Run Automation** types one of your saved scripts into that session. See [Settings → Automations](Settings#automations).

## When something's missing

See [Troubleshooting](Troubleshooting#connection-manager) for an empty GCP tree, missing roots, and failed connections.

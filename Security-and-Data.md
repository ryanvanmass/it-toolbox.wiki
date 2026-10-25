# Security and Data

What IT Toolbox stores, where it lives, what is encrypted, and which servers it talks to. Written for administrators deciding whether and how to deploy it.

## Where your data lives

The app keeps its own state in a per-user data folder (`platformdirs.user_data_dir("it-toolbox")`):

| Platform | Location |
|---|---|
| Linux | `~/.local/share/it-toolbox/` |
| Windows | a folder under `%LOCALAPPDATA%\it-toolbox\` |
| macOS | `~/Library/Application Support/it-toolbox/` |

Installing, updating or uninstalling **never touches** this folder. Files include:

| File | Holds |
|---|---|
| `selected_projects.json` | Which GCP projects you chose to show |
| `manual_connections.json` | Manual connections (passwords **encrypted**) |
| `instance_rdp_credentials.json` | Per-VM RDP logins for GCP VMs: username, and password **encrypted** |
| `qemu_hosts.json` | Registered libvirt hosts and their Deploy VM defaults |
| `qemu_vm_ip_overrides.json` | Guest IPs you set by hand |
| `instance_ssh_username_overrides.json` | The username you granted access under, per GCP VM |
| `glinet_hosts.json` | GL.iNet routers (passwords **encrypted**) |
| `jumpcloud_api_key.age` | Your JumpCloud API key, **encrypted** |
| `automations.json` | Your saved [automations](Settings#automations): name, shell and script text, **not encrypted**. Don't put passwords in them |
| `disabled_modules.json` | Which modules you hid in [Settings → Modules](Settings#modules) |
| `recent_mbox_files.json` | Paths of recently opened `.mbox` files ([Mbox Browser](Mbox-Browser)) |
| `recent_eml_files.json` | Paths of recently opened `.eml` files |
| `sftp_server_test*.json`, `ftp_server_test*.json` | Last settings and saved tests of the [load-test tools](SFTP-Server-Test); **never the password** |
| `cockpit_machines.json` | Machines added under the [Cockpit](Cockpit) module (host, SSH details, detected tools); no passwords. Created on first run by merging the three files below, matched on user@host:port |
| `proftpd_servers.json`, `hosting_servers.json`, `scheduler_servers.json` | Servers added to the [ProFTPD Manager](ProFTPD-Manager), [Hosting Manager](Hosting-Manager) and [Scheduler Manager](Scheduler-Manager); no passwords |
| `pre-restore-backups/` | The safety zip of your previous config, written each time you **Restore Config…** |
| `wsl/` | (Windows) The app's WSL distro disk and its version marker |
| a few small single-value files | Default username, RDP resolution and keyboard layout, double-click action, terminal font size, rclone location, SSH-key choices, the pre-release update toggle |

On Windows, downloaded FreeRDP DLLs live in `%LOCALAPPDATA%\it-toolbox\freerdp`.

**Config backups** (Settings → General → Backup & Restore) contain every flat file in the table above, with secrets still **encrypted** exactly as on disk; a backup never contains a plaintext secret. They don't include the subfolders (downloaded tools, the WSL distro, earlier safety backups) or rclone's config. Store the zip like any other file holding your connection list.

## What is encrypted

Four kinds of secret are stored by the app, and none in plaintext:

- the **JumpCloud API key**
- **GL.iNet router passwords**
- **manual-connection passwords**
- **saved RDP passwords for GCP VMs** (set by *Set Password…* or *RDP Credentials…*)

Each is encrypted with [age](https://age-encryption.org) (via `pyrage`) **to your SSH key**, by default one from `~/.ssh` (ed25519 or RSA). Consequences:

- You need an SSH key pair for these features. Without one there's nothing to encrypt to, and the app tells you rather than storing anything unencrypted.
- Decryption happens only when the secret is actually needed (opening a router's dashboard, connecting to a manual host or a VM over RDP), not when lists load. So **browsing the tree never prompts for a passphrase**.
- **Passphrase-protected SSH keys:** encrypting only needs your *public* key, so saving always works. Decrypting needs the private key. The JumpCloud key prompts you for the passphrase. For router, manual-connection and RDP passwords the app does **not** ask for it: it falls back to its normal password prompt, so a saved password is of no use to you if your key has a passphrase.
- If you lose or replace your SSH key, the stored secrets can't be recovered; re-enter them.
- Anyone who can read your private key (and its passphrase, if any) can decrypt them. This protects against casual file access and accidental sharing of the data folder, not against someone who has your `~/.ssh`.

## What is never stored

- **A password you type into the RDP prompt:** it's used for that connection only. (To have a VM remember its RDP password, use *RDP Credentials…*, or *Set Password…*, which saves the new login for you. Both store it encrypted, as above.)
- **The plain-text password from *Set Password…*:** the dialog masks it and offers a **Copy Password** button, and only its encrypted copy is kept. Once you close the dialog the plain-text password can't be shown again. While it's on your clipboard, treat it like any copied password.
- **Google credentials:** held by the **gcloud CLI** in its own store. The app asks gcloud for a fresh access token each time it needs one and never caches it.
- **rclone remote credentials:** delegated to rclone's own config file, not the app's data folder.

## Things worth knowing

- **Upload Public Key…** adds your SSH public key to a VM's instance metadata. It stays there, and grants access, until someone removes it in Google Cloud.
- **SSH gateway passwords** (Manual connections) are passed to `ssh` through a short-lived, owner-only helper script (`SSH_ASKPASS`) plus an environment variable of the `ssh` process, so they aren't typed into a terminal. The helper is a temporary file.
- **SSH keys and the WSL distro (Windows):** if you set up [Linux tools](Settings#linux-tools-wsl), your `%USERPROFILE%\.ssh\id_*` private keys and `known_hosts` are **copied into the app's WSL distro** (at setup, at each app start, and on *Copy SSH Keys into WSL*) so `qemu+ssh://` works from there. Anyone with access to your WSL distros can read them, just as with `~/.ssh` on Windows. **Remove Linux Tools** deletes that copy. The app talks to its helper inside the distro over `127.0.0.1` with a per-session token, and connection details are passed in that channel rather than on a command line.
- **Recovery keys (JumpCloud):** Identity Management shows a device's escrowed disk-encryption recovery key in its detail panel to anyone using your API key. It isn't stored by the app.
- **Cloud Storage mounts** run `rclone mount` with rclone's control API on a random `127.0.0.1` port, protected by a random per-mount password passed through the environment (not the command line). Mounts end when the app quits.
- **SFTP host keys** are read from and (on your confirmation) added to `~/.ssh/known_hosts`. SFTP over a GCP IAP tunnel skips host-key checking because the local tunnel port has no host identity.
- **GL.iNet SSL verification** is off by default because routers use self-signed certificates. Turn it on if yours has a trusted certificate.
- **FreeRDP DLL fetch (Windows)** downloads a prebuilt bundle from a URL hard-coded in `fetch_freerdp_windows.ps1` (in the repository's `src/it_toolbox/resources/scripts/`), not from GitHub. Read that script, or build the DLLs yourself with vcpkg ([Settings](Settings#freerdp-windows)).
- **`python-glinet` is GPLv3** and is deliberately not bundled, so IT Toolbox (Apache-2.0) never distributes GPL code. If you install it, that's your decision under its licence.

## Network destinations

Useful for firewall or proxy allow-lists:

| Destination | Used for |
|---|---|
| Google Cloud APIs (`*.googleapis.com`) | Listing projects, VMs and buckets; power actions; password reset; metadata; IAM policies and role titles (Identity Management); `gcloud components update` |
| `tunnel.cloudproxy.app` | IAP TCP tunneling for RDP/SSH/SFTP to GCP VMs |
| `accounts.google.com` and friends | The gcloud browser sign-in (performed by the gcloud CLI) |
| `console.jumpcloud.com` | JumpCloud Identity Management |
| `api.github.com`, `github.com` | Update checks, (Windows) installer download, and (Windows) the Linux tools distro download |
| `downloads.rclone.org` | Only if you click **Download rclone…** |
| the host in `fetch_freerdp_windows.ps1` | Only if you click **Fetch FreeRDP DLLs** |
| your own hosts | QEMU (`virsh` over SSH), Manual connections, GL.iNet routers, rclone remotes |

## Environment variables

| Variable | Effect |
|---|---|
| `IT_TOOLBOX_LOG_LEVEL` | Set to `DEBUG` for verbose logging |
| `IT_TOOLBOX_FREERDP_DIR` | Folder containing the FreeRDP 3 DLLs (Windows) |

## Reporting a vulnerability

Please don't post security issues in public. Use GitHub's private vulnerability reporting on the repository's **Security** tab if it's enabled, or contact the maintainer directly.

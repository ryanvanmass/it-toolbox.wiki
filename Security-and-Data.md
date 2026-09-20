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
| `qemu_hosts.json` | Registered libvirt hosts and their Deploy VM defaults |
| `qemu_vm_ip_overrides.json` | Guest IPs you set by hand |
| `instance_ssh_username_overrides.json` | The username you granted access under, per GCP VM |
| `glinet_hosts.json` | GL.iNet routers (passwords **encrypted**) |
| `jumpcloud_api_key.age` | Your JumpCloud API key, **encrypted** |
| a few small single-value files | Default username, RDP resolution and keyboard layout, double-click action, terminal font size, rclone location, SSH-key choices, the pre-release update toggle |

On Windows, downloaded FreeRDP DLLs live in `%LOCALAPPDATA%\it-toolbox\freerdp`.

## What is encrypted

Three kinds of secret are stored by the app, and none in plaintext:

- the **JumpCloud API key**
- **GL.iNet router passwords**
- **manual-connection passwords**

Each is encrypted with [age](https://age-encryption.org) (via `pyrage`) **to your SSH key**, by default one from `~/.ssh` (ed25519 or RSA). Consequences:

- You need an SSH key pair for these features. Without one there's nothing to encrypt to.
- Decryption happens only when the secret is actually needed (opening a router's dashboard, connecting to a manual host), not when lists load. So **browsing the tree never prompts for a passphrase**.
- If your private key is **passphrase-protected**, you're asked for the passphrase at that moment. If you lose or replace the key, the stored secrets can't be recovered; re-enter them.
- Anyone who can read your private key can decrypt them. This protects against casual file access and accidental sharing of the data folder, not against someone who has your `~/.ssh` and its passphrase.

## What is never stored

- **RDP passwords for GCP VMs:** you're prompted on every connection.
- **Passwords from *Set Password…*:** shown once in a dialog.
- **Google credentials:** held by the **gcloud CLI** in its own store. The app asks gcloud for a fresh access token each time it needs one and never caches it.
- **rclone remote credentials:** delegated to rclone's own config file, not the app's data folder.

## Things worth knowing

- **Upload Public Key…** adds your SSH public key to a VM's instance metadata. It stays there, and grants access, until someone removes it in Google Cloud.
- **SSH gateway passwords** (Manual connections) are passed to `ssh` through a short-lived, owner-only helper script (`SSH_ASKPASS`) plus an environment variable of the `ssh` process, so they aren't typed into a terminal. The helper is a temporary file.
- **SFTP host keys** are read from and (on your confirmation) added to `~/.ssh/known_hosts`. SFTP over a GCP IAP tunnel skips host-key checking because the local tunnel port has no host identity.
- **GL.iNet SSL verification** is off by default because routers use self-signed certificates. Turn it on if yours has a trusted certificate.
- **FreeRDP DLL fetch (Windows)** downloads a prebuilt bundle from a URL hard-coded in `scripts/fetch_freerdp_windows.ps1`, not from GitHub. Read that script, or build the DLLs yourself with vcpkg ([Settings](Settings#freerdp-windows)).
- **`python-glinet` is GPLv3** and is deliberately not bundled, so IT Toolbox (Apache-2.0) never distributes GPL code. If you install it, that's your decision under its licence.

## Network destinations

Useful for firewall or proxy allow-lists:

| Destination | Used for |
|---|---|
| Google Cloud APIs (`*.googleapis.com`) | Listing projects, VMs and buckets; power actions; password reset; metadata |
| `tunnel.cloudproxy.app` | IAP TCP tunneling for RDP/SSH/SFTP to GCP VMs |
| `accounts.google.com` and friends | The gcloud browser sign-in (performed by the gcloud CLI) |
| `console.jumpcloud.com` | JumpCloud Identity Management |
| `api.github.com`, `github.com` | Update checks and (Windows) installer download |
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

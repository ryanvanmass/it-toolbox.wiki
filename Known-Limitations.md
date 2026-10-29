# Known Limitations

An honest account of what has been checked against real systems and what hasn't. It is compiled from the maintainers' own engineering notes in the repository's `docs/` folder and from reading the code, so it reflects what's *recorded*, not necessarily everything that has been tried since. If you have tested something on the "unverified" list, please say so; that's genuinely useful.

## Verification status by feature

| Feature | Verified | Not verified / limits |
|---|---|---|
| **Embedded RDP** | Linux and Windows clients, against a real Windows RDP server (loopback and over a real network); mouse, keyboard, live rendering, resizing, fixed resolutions | No automated tests for the RDP core (manual smoke tests only). Clipboard is **local→remote text only**. On the Windows vcpkg build, NTLM fallback and RC4-based security modes are unavailable (normal NLA works). Whether it should replace external clients everywhere is undecided. The event-driven session loop and the opt-in RemoteFX graphics pipeline were checked on Linux against an xrdp container only; the Windows wait path and the graphics-pipeline toggle against a Windows server are **not yet tried**. The bitmap cache is deliberately off because it whites out the screen after a resize on xrdp. **On Apple Silicon Macs** a handler-pointer bug (variadic `PubSub_Subscribe` call) made embedded RDP time out or crash; it is fixed and tested on Linux but **not yet tried on a Mac** (a later change loads the FreeRDP libraries the same way on every platform, which also fixed embedded RDP failing on Windows with a `TypeError`; that fix is checked on Linux only, **not yet on a real Windows machine**). GPU drawing and opt-in H.264 (Settings → Remote Desktop) were checked on Linux against xrdp only; real GPUs, Metal/Direct3D, hardware H.264 decoding and Windows servers are **not yet tried**. There is no fallback to an external RDP client: if FreeRDP is missing, Connection Manager reports *RDP unavailable* |
| **IAP tunnels (RDP/SSH/SFTP to GCP)** | Implemented against the Cloud SDK's own tunnel protocol and used for real sessions | Needs correct IAM and firewall on the GCP side (see [Connection Manager](Connection-Manager#how-gcp-connections-work)) |
| **Windows installer and in-app updater** | Confirmed on a real Windows machine through the 0.3 beta series, including the update loop | Linux has no in-app installer; you install packages yourself. The macOS updater is listed under **macOS** below |
| **Linux `.deb` / `.rpm`** | Built in CI for one Python version each | Only that distro release; amd64 only |
| **QEMU / SPICE** | Against a real local libvirt/QEMU host on Linux | Guest-IP discovery parsing was checked with mocked `virsh` output, not a live guest. No macOS support |
| **QEMU / SPICE on Windows (WSL)** | On Linux with a container standing in for WSL: the built distro, a real VM's SPICE console through the helper, keyboard input | **Not yet run on a real Windows machine**: WSL install, distro setup, Check Tools, a real `qemu+ssh://` host and uninstall are all untested there |
| **VM deploy / configure** | Against a real disposable libvirt host with nested KVM | No cloud-init, no local-media upload, no multi-NIC editing, no snapshots. Removing a disk or NIC from a *running* VM may not take effect until the guest releases it |
| **SFTP / FTP client** | Largely against mocked servers | No drag-and-drop. Folder operations (New Folder, Rename, Delete, Change Permissions) can conflict with a running transfer. FTP has no permissions editing. No host-key checking over GCP tunnels |
| **GL.iNet dashboard** | One real router (GL-MT3000) | Other models/firmware may differ. VPN is read-only. Needs the separately installed, GPLv3 `python-glinet` |
| **Shell Launcher** | Linux | Windows discovery (WSL list, Git Bash, spawning shells) written from documented behaviour but **unconfirmed on real Windows** |
| **Cloud Storage** | Against a local-filesystem rclone remote on Linux; **Mount Locally** live-tested on Fedora (rclone 1.75.1) | **No real network backend tried**, no full OAuth flow completed, **Windows untested** (expected to work). Mounting untested on real macOS and Windows. Folder search doesn't look into subfolders |
| **Identity Management (JumpCloud)** | Serial search, recovery key, bound users and permission level against a real org; the rest with mocked responses | Other field names are unconfirmed; a wrong field name yields blank values silently. Read-only by design |
| **Identity Management (GCP)** | Unit tests with mocked Google responses | Not recorded against a real project. Read-only |
| **Update gcloud** | Unit tests against gcloud's real error wording | Not run against a real gcloud install; the Windows self-update path is unverified |
| **Session automations** | Unit tests, including a script run through a real local shell | **Not yet run against a live RDP or SSH host.** RDP typing assumes a US layout, and a remote Caps Lock flips case. A long script on a slow desktop may drop keys. Nothing is read back from the session |
| **Mbox Browser** | Unit tests and an offscreen render | Not tried against a very large real-world archive |
| **Config backup / restore** | Unit tests; beta builds v0.3.9-beta.1 and beta.2 | Secrets only work after a restore on a machine with the same SSH key |
| **General Tools: Scheduler Manager** | Live over SSH against an AlmaLinux 10 systemd container (non-root user with sudo password): every helper call, then the GUI driven offscreen | Not compared side by side with the real Cockpit page; alert delivery to real Google Chat or Healthchecks.io endpoints and Windows/macOS untested |
| **General Tools: ProFTPD / Hosting Managers** | Against a real ProFTPD 1.3.8 and an AlmaLinux 10 container over SSH | ProFTPD: not tried on AlmaLinux/SELinux or via `docker exec` on TrueNAS. Hosting: not tried on Ubuntu or with real Let's Encrypt issuance. Live-tested only up to a deployed site; Nextcloud update, Office and draw.io, Forgejo, Zabbix, package repository sites, backups to a real destination and the CloudPanel import are covered by unit tests with recorded helper replies, and the storage move failed in the container lab (no bind mounts) |
| **Cockpit module** | Live over SSH against an AlmaLinux 10 container (password prompt once, detection, Scheduler tab, ProFTPD install page) | Other module combinations and Windows/macOS untested |
| **Embedded terminal (tmux, nano, vim)** | Offscreen on Fedora: tmux, nano and vi driven in the widget | Windows (ConPTY), macOS and a real desktop session untested |
| **General Tools: SFTP / FTP Server Test** | SFTP against a real OpenSSH server; FTP and FTPS against a local pyftpdlib server (no errors, folders cleaned up) | Not tried against other FTP server products |
| **Light/dark theme and UI refresh** | Offscreen screenshots and unit tests on Linux | **Not yet seen on real Windows or macOS** |
| **macOS** | The `.dmg` builds in CI and must pass a signature check and a headless launch. The maintainer tested v0.3.11-beta.3 on a real Apple Silicon Mac and everything worked | Apple Silicon only. Ad-hoc signed, not notarized, so the first launch needs right-click → Open. Embedded RDP needs Homebrew FreeRDP. No QEMU/SPICE. Cloud Storage mounting is untested there. Embedded RDP wasn't covered by the Mac test (see above); in-app update from one `.dmg` to a newer one and the external launchers haven't run on a Mac |

## Deliberately out of scope

- Password reset, account unlock and MFA settings for JumpCloud (no confirmed public API), and Remote Assist.
- RDP clipboard from remote to local, and file/non-text clipboard formats.
- SPICE clipboard from guest to host, and non-text formats (host to guest text works with spice-vdagent; the Windows WSL route is untested on real Windows).
- Embedded SPICE on macOS.
- Automated OS installs for QEMU VMs.
- Editing VPN tunnels on GL.iNet routers.
- Upload and delete in the GCS bucket browser (use [Cloud Storage](Cloud-Storage) instead).

## Documentation caveat

Some of the repository's own `docs/` notes and its README are behind the code. Examples found while writing this wiki (some may since have been fixed): the README still mentions a JumpCloud Remote Assist link that was removed, and an external `mstsc`/`xfreerdp` RDP fallback that the current app doesn't use; the Cloud Storage note lists upload and delete as out of scope though the browser has both; the QEMU provisioning note lists boot-order editing as deferred though the Configure dialog has it. **This wiki follows the code.** If you find a page here that's wrong, the code is the tiebreaker, and a correction is welcome.

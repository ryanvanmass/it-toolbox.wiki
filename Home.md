# IT Toolbox

IT Toolbox is a cross-platform desktop app for IT staff. It puts the tools for reaching and managing infrastructure in one window: Google Cloud VMs over Identity-Aware Proxy (no public IP or VPN), local QEMU/libvirt VMs, hand-registered servers, cloud storage, and your identity provider.

> **Version note.** These pages were last brought up to date against **v0.3.13-beta.1** (October 2026). The app moves quickly, so when a page and the app disagree, trust the app and please fix the page. Where the maintainers' own notes say a feature is unverified, the page says so.

## Start here

| I want to… | Read |
|---|---|
| Install the app | [Installation](Installation) |
| Get connected for the first time | [Getting Started](Getting-Started) |
| Fix something that isn't working | [Troubleshooting](Troubleshooting) |
| Know where my data and credentials go | [Security and Data](Security-and-Data) |
| Contribute code | [Contributing](Contributing) and [Architecture](Architecture) |
| Cut a release | [Releasing](Releasing) |

## What's in the app

Each item in the left sidebar is a **module**. Sessions from any module (terminals, RDP, SPICE, file browsers) open as tabs in one shared pane below the module's header, so you can switch between them without leaving your place. You can hide modules you don't use in [Settings → Modules](Settings#modules).

| Module | What it does | Needs |
|---|---|---|
| [Connection Manager](Connection-Manager) | Browse GCP projects and VMs; connect by RDP, SSH, or SFTP over IAP; browse GCS buckets | gcloud CLI (for sign-in) |
| [QEMU and SPICE](QEMU-and-SPICE) | Manage libvirt hosts and VMs, open an embedded SPICE console, deploy and configure VMs | `virsh` on Linux; on Windows, the app's Linux tools (WSL) |
| [Manual Connections and SFTP](Manual-Connections-and-SFTP) | Your own RDP / SSH / SFTP / FTP targets, optionally through an SSH gateway; a two-pane file transfer client | nothing extra |
| [GL.iNet Dashboard](GL.iNet-Dashboard) | Status, clients, WiFi, VPN and reboot for GL.iNet routers | `python-glinet` (optional, not bundled) |
| [Shell Launcher](Shell-Launcher) | Launch any shell installed on this machine in an embedded terminal | nothing |
| [Cloud Storage](Cloud-Storage) | Configure, browse, search and locally mount any [rclone](https://rclone.org) remote (S3, SFTP, WebDAV, Drive, …) | `rclone` CLI (plus a FUSE layer for mounting) |
| [Cockpit](Cockpit) | One machine entry that lists the ProFTPD, Hosting and Scheduler managers it has installed | SSH access to the machine |
| [General Tools](General-Tools) | Standalone utilities: [Mbox Browser](Mbox-Browser), [EML Viewer](EML-Viewer), [SFTP](SFTP-Server-Test) and [FTP](FTP-Server-Test) server load tests, [ProFTPD Manager](ProFTPD-Manager) and [Hosting Manager](Hosting-Manager), [Scheduler Manager](Scheduler-Manager) | nothing (the managers need SSH to the server) |
| [Identity Management](Identity-Management) | Browse JumpCloud devices and users, and see who has access to your GCP projects | JumpCloud API key; gcloud sign-in for GCP |
| [Settings](Settings) | Updates, which modules to show, integrations, config backup and restore, RDP and terminal preferences, and your library of session automations | nothing |

## Platform support at a glance

| | Linux | Windows | macOS |
|---|---|---|---|
| Packaged install | `.deb` (Ubuntu) and `.rpm` (Fedora), amd64 | Installer (`setup.exe`) | `.dmg`, Apple Silicon only |
| Embedded RDP | yes (needs system FreeRDP 3) | yes (Settings can fetch the DLLs) | yes (needs Homebrew FreeRDP 3) |
| Embedded SPICE and QEMU/libvirt | yes | yes, through an app-managed WSL distro (not yet tested on real Windows) | no |
| In-app "Download & Install" updates | no (download the package yourself) | yes | yes |

See [Known Limitations](Known-Limitations) for what has and hasn't been verified on real systems.

## About these docs

The repository's `docs/` folder holds the maintainers' engineering notes: design decisions, verification logs, and hand-off notes. They are more detailed than this wiki but written for people working on the code, and some are dated. This wiki is the user-facing and contributor-facing layer on top.

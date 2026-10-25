# QEMU and SPICE

Connection Manager can manage VMs on **QEMU/libvirt** hosts: see their state, control power, open an **embedded SPICE console**, reach the guest over SFTP, and deploy or reconfigure VMs. It works by driving the standard `virsh` and `virt-install` command-line tools.

## Requirements

On **Windows**, skip this list: see [Windows](#windows) below.

- **`virsh`** on your PATH. Without it the **QEMU** root doesn't appear at all. (Settings → Integrations → *QEMU / libvirt* shows whether it was found.)
- **`virt-install`** for *Deploy VM…*. Without it that menu item is shown greyed out.
- **For the embedded SPICE console (Linux only):** the GObject-Introspection SPICE client library and PyGObject, which come from your system package manager and can't be installed from PyPI:
  - Fedora: `python3-gobject` and `spice-glib`
  - Debian/Ubuntu: `python3-gi` and `gir1.2-spiceclientglib-2.0`

  When running from source, the venv must be able to see system packages: create it with `python -m venv --system-site-packages .venv`, or set `include-system-site-packages = true` in an existing `.venv/pyvenv.cfg`. Without SPICE support, *Connect via SPICE* isn't offered.
- Your user needs permission to run `virsh` against the host (on Linux, typically membership in the `libvirt` group for local hosts, or working SSH access for remote ones).

## Windows

The QEMU tree, power actions, Deploy VM, Configure and the embedded SPICE console also work on Windows. They run inside a small Linux distro the app installs and manages under **WSL2**, so you don't install `virsh` or SPICE yourself, and the console still opens in a normal tab.

1. Open **Settings → Integrations → Linux tools (WSL)**.
2. If WSL isn't installed, click **Install WSL…** (needs administrator access and usually a restart).
3. Click **Set Up Linux Tools**. It's a one-time download of about 80 MB.
4. Optionally click **Check Tools** to confirm everything inside the distro works.

After that the QEMU root appears in Connection Manager as it does on Linux. Notes:

- The distro has its own `~/.ssh`. For `qemu+ssh://` hosts, the app copies your Windows SSH keys (`%USERPROFILE%\.ssh\id_*`) and `known_hosts` into it at setup and at every app start; use **Copy SSH Keys into WSL** after adding a key. Keys that only exist in the Windows ssh-agent aren't copied.
- The first QEMU action after a reboot can take a few seconds while the distro starts (the app starts it in the background at launch).
- Uninstalling IT Toolbox removes the distro too. You can open a shell in it with `wsl -d it-toolbox`, and it also shows in [Shell Launcher](Shell-Launcher).

This was verified on Linux with a container standing in for WSL, rendering a real VM's console through the same helper. It has **not been run on a real Windows machine yet**. See [Known Limitations](Known-Limitations).

macOS has no QEMU or SPICE support.

## Register a host

Right-click the **QEMU** root → **Manage Hosts…**, then add each host:

- **Name**: any label.
- **URI**: the libvirt connection URI, for example `qemu+ssh://user@host/system` for a remote host, or `qemu:///system` for the machine you're on.
- **Defaults for "Deploy VM…"**: optional per-host defaults (memory, vCPUs, disk size, disk storage pool, network, ISO storage pool, OS variant) so you don't retype them.

The host's VMs appear beneath it. For a remote (`qemu+ssh://`) host, the SPICE console is reached through an SSH tunnel the app opens to the host, because libvirt normally binds a VM's SPICE server to the host's loopback address; so you need working SSH access to that host.

## Working with a VM

Right-click a VM:

| Action | What it does |
|---|---|
| **Connect via SPICE** | Opens the embedded console in a session tab. Double-click does the same; QEMU VMs always launch SPICE. |
| **Connect via SFTP** | Opens the [file client](Manual-Connections-and-SFTP#the-sftpftp-client) to the guest on port 22. |
| **Start / Pause / Resume / Shutdown / Reset…** | Power control. |
| **Configure…** | Change the VM's resources. See below. |
| **Set IP Address…** | Manually tell the app the guest's IP. See below. |

### Guest IP discovery (for SFTP)

The app tries to find the guest's IP through `virsh domifaddr`, using the QEMU guest agent, then the DHCP lease record, then the ARP cache, in that order of reliability. A guest on a **bridged** network with none of those (common for a brand-new VM) won't be found. Use **Set IP Address…** once and the app remembers it for that VM.

SFTP to a guest goes directly to its LAN address with normal host-key checking (unlike the ephemeral tunnel port used for GCP).

## Deploy a VM

Right-click a **host** → **Deploy VM…** to create a VM there:

- Choose disk size, RAM, vCPUs, storage pool and network.
- Optionally pick an **ISO that is already in the host's storage** as install media, and an OS variant. The variant list is the full, searchable list of valid values; the app does **not** guess it from the ISO, so pick the right one (it defaults to `generic`).

What deploying **doesn't** do: it does **not** automate the OS install. With an ISO attached, the VM boots into the installer; with no ISO, it boots its fresh, empty disk. Either way, finish the install (or use the VM) through the embedded SPICE console. (A VM can't be created "blank": with no ISO the app boots the new disk directly.)

## Configure a VM

Right-click a VM → **Configure…**. It works on running and stopped VMs, and nothing is applied until you press **OK**. You can:

- **Resize vCPUs and memory.** This is staged for the VM's **next restart**, even if it's running.
- **Add or remove disks.** Adding applies immediately. Removing a disk from a *running* VM is only a request: `virsh` reports success, but the guest OS has to release the device, so it may not actually disappear until later. The dialog warns you.
- **Change or eject CD-ROM media.** Shown only if the VM has a CD-ROM device (a VM deployed with no ISO has none). Applies immediately.
- **Change the network**, only for VMs with **exactly one** network interface. The same running-VM caveat as disk removal applies.
- **Change the display device** (SPICE or VNC). This is mainly a recovery path: if *Connect via SPICE* fails with "no SPICE port available", the VM was probably created with VNC graphics. Applies at next restart.
- **Reorder the boot devices** (hard disk, CD-ROM, network).

## Clipboard

Text copied on your machine can be pasted inside an embedded SPICE session, as long as the guest runs **spice-vdagent**. It is **host to guest, text only**, and every open SPICE tab receives the host clipboard. Copying inside the guest doesn't reach your machine, and files and other formats aren't shared. On Windows, where SPICE runs inside the [WSL helper](#windows), the text is relayed to the helper; that path has not been tried on a real Windows machine.

## Not supported

- Cloud-init or unattended OS installs.
- Uploading an ISO from your machine to the host. The media has to already be on the host.
- Editing the network on VMs with more than one interface, and snapshots.
- Automatic OS-variant detection from the ISO.

The repository's `docs/qemu-vm-provisioning-status.md` has the engineering detail behind these behaviours (some of its "deferred" list is out of date; the Configure dialog above is current).

## Verification status

The maintainers' notes record this being exercised against real libvirt/QEMU hosts on Linux, not just mocked. The clipboard was verified live against a nested Fedora guest with spice-vdagent. The Windows route is unverified on real Windows (see [above](#windows)). The guest-IP discovery parsing was checked against mocked `virsh` output, not a live guest. See [Known Limitations](Known-Limitations).

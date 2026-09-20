# Manual Connections and SFTP

The **Manual** root in Connection Manager holds machines you register yourself: anything reachable by RDP, SSH, SFTP or FTP that isn't in GCP or libvirt. It is always available.

## Add a connection

Right-click **Manual** → **Manage Connections…** and fill in:

| Field | Notes |
|---|---|
| **Name** | The label shown in the tree. |
| **Host** | Hostname or IP. |
| **Kind** | **RDP**, **SSH**, **SFTP** or **FTP**. |
| **Port** | Defaults to the standard port for the kind. |
| **Username** | Optional. Leave blank to use the default or be prompted. |
| **Password** | Optional. Leave blank to be prompted (or to use a key) each time. When editing, leaving it blank keeps the one already stored. |
| **Connect via an SSH gateway** | Optional. Reach the host through a bastion, with its own host, port, username and password. |

Double-click a connection, or right-click → **Connect via RDP / SSH / SFTP / FTP** (the label follows the kind you chose), to open it in a session tab. A manual connection always uses its own configured kind; the [Double-Click Action](Settings#double-click-action) setting doesn't apply to it.

Stored passwords are encrypted, not kept in plaintext. See [Security and Data](Security-and-Data#what-is-encrypted).

## The SFTP/FTP client

"Connect via SFTP" and "Connect via FTP" open a FileZilla-style **two-pane** client: your local files on one side, the remote server on the other. The same client opens for **GCP VMs** (SFTP over the IAP tunnel) and **QEMU guests** (SFTP to the guest's IP).

### Transferring

- **Double-click a file** to transfer it: a remote file downloads to the local pane's folder, a local file uploads to the remote folder. Double-clicking a **folder** just opens it.
- Right-click for **Download** / **Upload**, which also accept **folders** and copy them recursively.
- Transfers run through a **queue** shown below the panes. **Expand** gives the queue the whole tab (useful for big recursive transfers) and **Clear Completed** removes finished rows. Failed rows stay until you've seen them.
- Remote folders can also be managed: **New Folder**, **Rename**, **Delete**, and (SFTP only) **Change Permissions…**.

### Host keys

The client checks your `~/.ssh/known_hosts`. The first time you connect to a host that isn't in it, a dialog shows the server's **SHA256 fingerprint** and asks whether to trust it. Compare it with the server's own `ssh-keygen -lf` output. If you accept, the key is added to `~/.ssh/known_hosts`, exactly as accepting it in a normal `ssh` client would. If a host's key **changes**, the connection is refused with an explanation, with no one-click override; if you expect the change, remove the old entry from `known_hosts` yourself. SFTP through a **GCP IAP tunnel** doesn't check host keys, because the local tunnel port has no meaningful host identity.

### Limitations

- **No drag-and-drop**, neither between the panes nor from your file manager.
- **FTP has no permissions editing.** Plain FTP has no standard way to do it, so *Change Permissions…* is SFTP-only.
- **New Folder / Rename / Delete / Change Permissions** aren't queued, so using one while a transfer is running can conflict with it. Wait for transfers to finish first.
- The client was developed and tested mostly against mocked servers; the maintainers' notes don't record extensive testing against many real FTP/SFTP servers.

## SSH and RDP to a manual host

- **SSH** opens the same embedded terminal as for GCP VMs.
- **RDP** opens the same embedded RDP client as for GCP VMs. See [Connection Manager → RDP details](Connection-Manager#rdp-details).
- With an SSH gateway configured, the connection is tunneled through the bastion. The gateway password is handed to `ssh` through a short-lived helper script and environment variable rather than typed into a terminal; see [Security and Data](Security-and-Data#things-worth-knowing).

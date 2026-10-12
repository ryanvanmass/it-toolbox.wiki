# ProFTPD Manager

Part of [General Tools](General-Tools). The ProFTPD Manager manages FTP/SFTP servers set up by the **cockpit-proftpd** Cockpit module, without opening Cockpit. It offers everything the Cockpit page does (setup, users, groups, virtual directories, firewall, recent transfers) and adds a **Live Traffic** view in the style of FileZilla Server.

## How it works

The manager connects to the server over SSH and runs the module's own helper, `cockpit-proftpd-helper`, exactly the way the Cockpit page does. Both UIs read and write the same database and generated config, so you can use them side by side and changes made in one show up in the other.

- **Root access:** if the SSH user isn't root, commands go through `sudo`. Passwordless sudo just works; otherwise you are asked for the sudo password (again if it was wrong). **The sudo password is never stored.**
- **No module installed?** The tab offers **Install Bundled Helper**, which copies IT Toolbox's own copy of the same helper to `/usr/local/libexec/it-toolbox-proftpd/`. It deliberately avoids the module's path, so installing cockpit-proftpd later doesn't collide with it.
- **TrueNAS / Docker:** for the cockpit-proftpd Docker app, give the container name when adding the server, and commands run inside that container.

## Adding a server

Under **General Tools → ProFTPD Manager**, double-click **Add Server…** (or right-click → **Add ProFTPD Server…**) and fill in:

- **Name**, **Host**, **SSH port** and **SSH username**.
- **SSH key** (optional; your default keys and the SSH agent are tried otherwise).
- **Docker container** (only for the Docker/TrueNAS build).

The server is listed under **ProFTPD Manager**. Double-click it to open its tab, or right-click to **Open**, **Edit…** or **Remove**. Saved servers go in `proftpd_servers.json`, with no passwords.

## First-time setup

If ProFTPD isn't configured on the server yet, the tab offers **Install & Configure ProFTPD**. It installs the `proftpd` and `proftpd-sqlite` packages, creates a user database separate from the real system accounts, enables FTP on port 21 and SFTP on port 2222 with each user locked into their own folder, and starts the service. **Require encrypted login over plain FTP** is ticked by default and generates a self-signed certificate.

## Users

The **Users** tab lists every FTP/SFTP user. **Create User…**, or right-click a user for **Edit…**, **Reset Permissions**, **Lock**/**Unlock**, **Virtual Directories…** and **Delete…**. Select several to **Delete Selected**. Each user has:

| Setting | Options |
|---|---|
| Password | Leave blank when editing to keep the current one |
| Home directory | Defaults to `<FTP root>/<username>` |
| Protocol | FTP and SFTP, FTP only, or SFTP only |
| Storage quota | In MB, or Unlimited |
| Access | Read-only (can't upload, delete or rename) |
| SFTP public key | Paste an `ssh-ed25519` or `ssh-rsa` key to allow key login |
| Transfer speed | Unlimited, Medium (1 MB/s) or Slow (128 KB/s) |
| Login | Locked (login disabled, password and key kept for later) |
| Expiry | An optional date after which the account stops working |

**Virtual Directories…** maps other folders on the server into a user's view, read-write or read-only. **Open Firewall Ports** opens 21, 2222 and the passive-mode data range in firewalld, after asking.

## Groups

The **Groups** tab creates and deletes groups and adds or removes members. Virtual directories added to a group are shared with every member at once.

## Recent Activity

Completed uploads, downloads and deletions, with time, user, command, path and size. It is the same list Cockpit shows.

## Live Traffic

A live view of who is connected and what they are doing:

- **Connected sessions** at the top. Select one and click **Disconnect Selected** (or right-click → **Disconnect**). Disconnect only ever signals a process that really is `proftpd`.
- **Traffic** below: every command and the server's response as it happens, with time, session, client, user, protocol, command and response. Filter by user, client, command or response, **Pause**, toggle **Auto-scroll**, or **Clear**.

**Live Traffic is opt-in per server.** **Turn On Live Logging** writes a separate log config, `/etc/proftpd/conf.d/it-toolbox-live-log.conf`, checks it with `proftpd --configtest`, and reloads ProFTPD without dropping anyone connected. The Cockpit module's own config is never touched. **Turn Off Live Logging** removes it again.

## Verification status

Verified end to end against a real ProFTPD 1.3.8 in a Debian container: sudo password (including a wrong one), setup, user, group and virtual-directory changes, live FTP and SFTP traffic, Disconnect, and installing the bundled helper. **Not yet tried** on a real AlmaLinux/SELinux host or through `docker exec` on TrueNAS. See [Known Limitations](Known-Limitations).

# General Tools

General Tools holds standalone utilities that don't belong to a particular connection. Each tool is its own entry under **General Tools** in the sidebar, and its files open as tabs in the shared pane. It needs no account and no extra tools. You can hide it in [Settings → Modules](Settings#modules).

Tools: the **Mbox Browser**, the **EML Viewer**, the **SFTP Server Test** and **FTP Server Test** load testers, the **ProFTPD Manager** and the **Hosting Manager**.

## Mbox Browser

Opens `.mbox` mail archives so you can look through them without importing them into a mail client. Examples include a Google Takeout export, Thunderbird's local folders or an Apple Mail export. Files are opened **read-only**; the app never changes them.

### Opening a file

- Double-click **Open Mbox File…** under **Mbox Browser** in the sidebar, or right-click **General Tools** or **Mbox Browser** and choose **Open Mbox File…**. The file picker shows `.mbox`, `.mbx` and `.mbs` files (or *All files*).
- The 10 most recently opened files are listed under **Mbox Browser**. Double-click one to reopen it. A file that has moved or been deleted shows greyed out.
- Opening a file that already has a tab just switches to that tab.
- Right-click a recent file → **Remove from List**, or right-click **Mbox Browser** → **Clear Recent Mbox Files**.

A large archive takes a while to index. Progress shows in the tab and the status bar, and searching is enabled once indexing finishes.

### Browsing and searching

- The message list has **Date**, **From** and **Subject** columns, newest first. Click a column header to sort by it. A file icon marks messages with attachments.
- The **search box** filters as you type, matching subject, sender, recipients and date. Tick **Search message bodies** to also search the message text. Body search runs in the background, so it's slower on big files.
- Selecting a message shows it below the list. HTML-only mail is rendered **without loading remote images**, so opening a message doesn't contact the sender's servers.

### Attachments and saving

- **Double-click an attachment** to open it in your system's default app for that file type, from a temporary copy. Programs and scripts ask for confirmation first, because opening them runs them on your computer.
- Right-click an attachment → **Open** or **Save Attachment…**.
- Right-click a message in the list → **Save Message as .eml…** to export that one message, for example to open it in a mail client or attach it to a ticket.

## EML Viewer

Opens a single saved `.eml` message in its own tab, with its headers, body and attachments. It uses the same message view as the Mbox Browser, so a message looks and behaves the same in both: HTML mail is rendered without loading remote images, double-click an attachment to open it (programs and scripts ask first), right-click it to **Save Attachment…**.

- Double-click **Open EML File…** under **EML Viewer** in the sidebar, or right-click it.
- Recently opened files are listed under **EML Viewer**, as in the Mbox Browser. Opening a file that already has a tab switches to it.
- Files are read-only. Windows (CRLF) line endings and a leading mbox `From ` line are tolerated.

## SFTP Server Test

Puts load on an SFTP server. **New Test…** opens a tab where you set the host, port, username, password or private key, the folder to test in (home by default), how many concurrent actions to run, and a file-size range (KB/MB/GB). **Start** runs that many workers, each on its own SFTP connection, doing random uploads, downloads, listings, stats, renames, mkdirs and deletes until you press **Stop**.

The tab shows live ops/sec, operation count, errors, bytes up/down and connected workers, a per-operation table (count, errors, ops/sec, average and max latency) and the most recent errors.

- Everything happens inside a fresh `it-toolbox-sftp-test-<timestamp>-<random>` folder with a sub-folder per worker, so your real data isn't touched. The folder is removed when the test stops, unless you untick **Delete the test folder when finished**.
- Downloads are checked against the SHA-256 of what that worker uploaded, so corruption or truncation shows up as errors.
- A lost connection counts as an error and the worker reconnects after a short delay. An unknown host key gets the same fingerprint prompt as the FTP browser.
- Saved tests are listed in the sidebar. The last settings prefill the next tab; **passwords are never saved**.

## FTP Server Test

The same tool for FTP servers, with the same setup, live numbers and sidebar. An **Encryption** picker chooses plain FTP (the default) or explicit FTPS (AUTH TLS, with transfers encrypted too). Each worker uses its own connection inside a fresh `it-toolbox-ftp-test-…` folder that is removed afterwards. A 421 or 530 reply, or any socket/TLS error, makes the worker reconnect; other 4xx/5xx replies count as errors on a connection that is still usable. Servers without MLSD (vsftpd, IIS) are handled with a LIST fallback. **The FTPS certificate is not verified**, as in the FTP file browser.

## ProFTPD Manager

Manages ProFTPD servers set up by the **cockpit-proftpd** module, without opening Cockpit. Add a server (SSH host, user, optional key, and optionally a Docker container name for the TrueNAS build) and its tab offers what the Cockpit page does: install and configure, users with quotas, read-only, SFTP keys, speed tiers, lock, expiry and rename, groups, virtual directories, firewall ports and recent transfers. It adds a **Live Traffic** tab, in the style of FileZilla Server, with the connected sessions (with a **Disconnect** action) and every command and response streaming in.

- It runs the Cockpit module's own `cockpit-proftpd-helper` over SSH, with sudo when the user isn't root. The Cockpit page and this tool share one database and config, so you can use both side by side. A sudo password is prompted for and never stored.
- On a server without the module it can install a bundled copy of the helper to `/usr/local/libexec/it-toolbox-proftpd/`.
- **Live Traffic is opt-in per server.** Turning it on writes `/etc/proftpd/conf.d/it-toolbox-live-log.conf`, checks it with `proftpd --configtest` and reloads ProFTPD without dropping sessions. The module's own config is never touched. **Disconnect** only signals a process id that really is `proftpd`.
- Saved servers go in `proftpd_servers.json` (no passwords).

Verified end to end against a real ProFTPD 1.3.8 in a Debian container (sudo password including a wrong one, setup, user/group/virtual-directory changes, live FTP and SFTP traffic, Disconnect, bundled-helper install). **Not yet tried** on a real AlmaLinux/SELinux host or through `docker exec` on TrueNAS.

## Hosting Manager

Manages servers running the **cockpit-hosting** module. Add a server (SSH host, user, optional key) and its tab manages what the Cockpit page does:

- **Sites:** a filterable list; create static, PHP, reverse-proxy, Node.js, Python or container sites; edit domains, PHP version and settings, upstream, start command, environment and container image/port/volumes; start, stop, restart or pull apps; delete (optionally dropping databases or keeping files).
- **Per site:** **HTTPS** (Let's Encrypt over HTTP or DNS via Porkbun/Cloudflare, upload a certificate, remove), **Databases**, **Cron Jobs** (add, edit, enable/disable, run now, output), **SFTP** (enable, password, authorized keys), **Logs** (access, error, PHP, app output), custom **nginx** directives, and WordPress/Nextcloud deployment.
- **Databases** across the server; generated passwords are shown once.
- **Malware Scanning:** ClamAV status, schedule and action, scan now, and findings (quarantine, delete, ignore, restore).
- **Server:** stack status, install components and PHP versions, Let's Encrypt email, DNS provider credentials.

It calls the module's own helper (`/usr/libexec/cockpit-hosting/cockpit-hosting-helper`) over SSH with sudo, so both UIs share state. Unlike the ProFTPD Manager there is **no bundled helper**: the tab says so if the module isn't installed. Saved servers go in `hosting_servers.json` (no passwords).

Live-tested over SSH against an AlmaLinux 10 container (stack install, PHP/static/proxy/Node sites, custom nginx, logs, cron, SFTP, databases, custom certificate, a WordPress deploy). **Not yet tried** against an Ubuntu host or with real Let's Encrypt issuance.

### Verification status

The Mbox Browser and EML Viewer are covered by unit tests and were checked by rendering the app headless (offscreen); the Mbox Browser has **not been tried against a very large real-world archive**. The test, ProFTPD and Hosting tools are covered above. See [Known Limitations](Known-Limitations).

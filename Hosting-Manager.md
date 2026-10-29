# Hosting Manager

Part of [General Tools](General-Tools). The Hosting Manager manages web servers running the **cockpit-hosting** Cockpit module, a CloudPanel-style hosting panel, without opening Cockpit. It covers what the Cockpit page does: websites of several kinds, SSL certificates, databases, cron jobs, SFTP access, logs, WordPress and Nextcloud deployment, Nextcloud update, Office and draw.io, malware scanning and alerts, intrusion protection (fail2ban), traffic statistics, per-site backups, a CloudPanel import, and installing the server stack. It is in step with cockpit-hosting up to its Zabbix release (the on-hold container registry site is not covered). It is also reachable from the [Cockpit](Cockpit) module.

## How it works

The manager connects over SSH and runs the module's own helper, `/usr/libexec/cockpit-hosting/cockpit-hosting-helper`, with `sudo` when the SSH user isn't root. Both UIs therefore share the same state, and you can switch between them freely. If sudo needs a password you are asked for it; **it is never stored**.

Unlike the [ProFTPD Manager](ProFTPD-Manager), there is **no bundled helper**. If the module isn't installed on the server, the tab says so; install the cockpit-hosting package first.

## Adding a server

Under **General Tools → Hosting Manager**, double-click **Add Server…** (or right-click → **Add Hosting Server…**) and enter a name, host, SSH port, SSH user and an optional key. Double-click the server to open its tab, or right-click to **Open**, **Edit…** or **Remove**. Saved servers go in `hosting_servers.json`, with no passwords.

The server tab has these tabs: **Sites**, **Databases**, **Malware Scanning**, **Intrusion Protection**, **Backups** and **Server**.

## Sites

A filterable list of the server's websites. **Create Site…** asks for:

- **Type:** Static, PHP, Reverse proxy, Node.js, Python or Container, or a ready-made site: WordPress, Nextcloud, package repository, Forgejo or Zabbix. The site is created, the app deployed, and its admin login shown once. Choices whose server components are missing are greyed out, with the reason in the tooltip.
- **Domain** and optional **Aliases** (for example `www.example.com`).
- **Site user**: the Linux user the site runs as; chosen from the domain when left empty.
- Depending on the type: **PHP version**, **Upstream URL** (reverse proxy), **Start command** (Node.js and Python; defaults to `node server.js` or the venv's `python app.py`), or **Image**, **Container port** and **Volumes** (container sites, run with Podman). Apps also take **Environment** variables, one `KEY=value` per line.

Node.js, Python and container sites can be **started, stopped and restarted**; container sites can also **pull** a new image or update automatically through `podman auto-update`. **Disable Site / Enable Site** and **Move Files** (to another disk, with live progress) are on the site page. **Delete Site…** can also delete the site's databases or keep its files.

With no site selected the page shows a short placeholder. A selected site shows its domain as the heading with type, app and disabled state underneath. The **Settings** tab scrolls and is grouped into cards: **Overview** (paths and facts, with **Move Files**), app cards, **Site Settings** and a **Danger Zone** holding **Delete Site…**. App state shows green when active and red when failed.

Selecting a site shows its own tabs:

| Tab | What you can do |
|---|---|
| **Settings** | Domains, redirect HTTP to HTTPS, PHP version and PHP settings (`memory_limit`, upload size, execution time and so on), upstream, start command, environment, container image, port and volumes. **Deploy WordPress or Nextcloud…** installs either app into an empty PHP site, generating the admin password if you leave it blank. |
| **SSL** | Get a Let's Encrypt certificate by **HTTP challenge** or **DNS challenge** (Porkbun or Cloudflare), **Upload Certificate…** of your own, or **Remove SSL**, or **Use Self-Signed Certificate…** (1, 2, 5 or 10 years; relabelled **Make New…** once a site uses one, and remade when domains change). |
| **Databases** | The site's MariaDB databases: create, reset password, delete. |
| **Cron Jobs** | Add, edit, enable or disable, **Run Now**, **Show Output**, delete. |
| **SFTP** | Allow SFTP logins for the site's user, set or remove its password, and edit its authorized keys. Users are locked into the site's folder. |
| **Logs** | Access log, error log, PHP errors or app output, with a choice of how many lines. |
| **nginx** | The site's whole vhost template: **Discard Changes**, **Reset to Generated**, a **Placeholders** view, and a warning with **Show Generated Vhost** if recent changes couldn't be merged. Servers on cockpit-hosting release 6 or earlier keep the old custom-directives box. |
| **Traffic** | Bar chart, totals, top pages, visitors, 404s, referrers and status codes, for 24 hours up to 365 days. |
| **Backups** | The site's own schedule, its snapshots, and restoring files and/or databases. |

Site-type boxes also appear where they apply: Nextcloud sites get **Update Nextcloud…** (shows old → new version), Nextcloud Office and draw.io (**Set Up / Repair / Remove**) and Team folders; package repository sites get client commands, packages, upload, delete, rebuild index and a CI snippet; Forgejo sites get runners, admin, new password and update; Zabbix sites get container states, the Admin password, update, and an import from another Zabbix server. Cron jobs and backup schedules are checked with the server's systemd as you type, showing the next run or why the schedule is refused.

## Databases

Every database on the server, whichever site it belongs to: create, reset password, delete. **Generated passwords are shown once**, with a **Copy** button, so save them when they appear.

## Malware Scanning

ClamAV status, and settings to **scan all sites on a schedule** (`@daily` or cron syntax) with an action for findings: **Report only**, **Move to quarantine** or **Delete**. **Scan Now** runs a scan straight away. Findings can be quarantined, deleted, ignored or restored. An **Alerts** row opens **Alerts…** for Pushover and SMTP email, each with **Send Test Alert**; stored secrets are only sent when retyped, and the row shows the last alert that failed to send.

## Intrusion Protection

fail2ban status (or **Install fail2ban**): a protection summary, a **Settings** dialog (on/off, jails, attempts, time window, ban time, longer bans for repeat offenders, never-ban list), a jails table (Watching / Waiting for a site / Not running / Off) and banned addresses. Right-click one for **Unban** or **Unban and Never Ban Again**.

## Backups

Server-wide backup settings: destination (Drive, S3, SFTP or a local folder), schedule, retention, alerts, encryption password and recent runs.

## Importing from CloudPanel

The **Sites** tab has an **Import from CloudPanel** wizard: connect, choose sites, watch progress. The CloudPanel server is only read.

## Server

The status of the stack (nginx, MariaDB, Certbot, Node.js, Python, Podman, ClamAV, fail2ban, and the package repository and backup tools) and **Install Components…** to add any of them and extra PHP versions. Installs can take a long time; the tab waits up to 45 minutes. This tab also holds the **Let's Encrypt email** and the **DNS provider credentials** used for DNS challenges (a Porkbun API key and secret key, or a Cloudflare API token).

## Verification status

Live-tested over SSH against an AlmaLinux 10 container (including fail2ban, alerts, self-signed certificates, the vhost editor, traffic, disable/enable, schedule checks and site creation): stack install, PHP, static, proxy and Node.js sites, custom nginx, logs, cron, SFTP, databases, a custom certificate and a WordPress deploy. **Not yet tried** against an Ubuntu host or with real Let's Encrypt issuance. Nextcloud update, Office and draw.io, Forgejo, Zabbix, package repository sites, backups to a real destination and the CloudPanel import are covered only by unit tests with recorded helper replies; the storage move failed in the container lab (no bind mounts) and was reported correctly. See [Known Limitations](Known-Limitations).

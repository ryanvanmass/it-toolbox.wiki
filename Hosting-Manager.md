# Hosting Manager

Part of [General Tools](General-Tools). The Hosting Manager manages web servers running the **cockpit-hosting** Cockpit module, a CloudPanel-style hosting panel, without opening Cockpit. It covers what the Cockpit page does: websites of several kinds, SSL certificates, databases, cron jobs, SFTP access, logs, WordPress and Nextcloud deployment, malware scanning, and installing the server stack.

## How it works

The manager connects over SSH and runs the module's own helper, `/usr/libexec/cockpit-hosting/cockpit-hosting-helper`, with `sudo` when the SSH user isn't root. Both UIs therefore share the same state, and you can switch between them freely. If sudo needs a password you are asked for it; **it is never stored**.

Unlike the [ProFTPD Manager](ProFTPD-Manager), there is **no bundled helper**. If the module isn't installed on the server, the tab says so; install the cockpit-hosting package first.

## Adding a server

Under **General Tools → Hosting Manager**, double-click **Add Server…** (or right-click → **Add Hosting Server…**) and enter a name, host, SSH port, SSH user and an optional key. Double-click the server to open its tab, or right-click to **Open**, **Edit…** or **Remove**. Saved servers go in `hosting_servers.json`, with no passwords.

The server tab has four tabs: **Sites**, **Databases**, **Malware Scanning** and **Server**.

## Sites

A filterable list of the server's websites. **Create Site…** asks for:

- **Type:** Static, PHP, Reverse proxy, Node.js, Python or Container.
- **Domain** and optional **Aliases** (for example `www.example.com`).
- **Site user**: the Linux user the site runs as; chosen from the domain when left empty.
- Depending on the type: **PHP version**, **Upstream URL** (reverse proxy), **Start command** (Node.js and Python; defaults to `node server.js` or the venv's `python app.py`), or **Image**, **Container port** and **Volumes** (container sites, run with Podman). Apps also take **Environment** variables, one `KEY=value` per line.

Node.js, Python and container sites can be **started, stopped and restarted**; container sites can also **pull** a new image or update automatically through `podman auto-update`. **Delete Site…** can also delete the site's databases or keep its files.

Selecting a site shows its own tabs:

| Tab | What you can do |
|---|---|
| **Settings** | Domains, redirect HTTP to HTTPS, PHP version and PHP settings (`memory_limit`, upload size, execution time and so on), upstream, start command, environment, container image, port and volumes. **Deploy WordPress or Nextcloud…** installs either app into an empty PHP site, generating the admin password if you leave it blank. |
| **SSL** | Get a Let's Encrypt certificate by **HTTP challenge** or **DNS challenge** (Porkbun or Cloudflare), **Upload Certificate…** of your own, or **Remove SSL**. |
| **Databases** | The site's MariaDB databases: create, reset password, delete. |
| **Cron Jobs** | Add, edit, enable or disable, **Run Now**, **Show Output**, delete. |
| **SFTP** | Allow SFTP logins for the site's user, set or remove its password, and edit its authorized keys. Users are locked into the site's folder. |
| **Logs** | Access log, error log, PHP errors or app output, with a choice of how many lines. |
| **nginx** | Custom nginx directives for the site. |

## Databases

Every database on the server, whichever site it belongs to: create, reset password, delete. **Generated passwords are shown once**, with a **Copy** button, so save them when they appear.

## Malware Scanning

ClamAV status, and settings to **scan all sites on a schedule** (`@daily` or cron syntax) with an action for findings: **Report only**, **Move to quarantine** or **Delete**. **Scan Now** runs a scan straight away. Findings can be quarantined, deleted, ignored or restored.

## Server

The status of the stack (nginx, MariaDB, Certbot, Node.js, Python, Podman, ClamAV) and **Install Components…** to add any of them and extra PHP versions. Installs can take a long time; the tab waits up to 45 minutes. This tab also holds the **Let's Encrypt email** and the **DNS provider credentials** used for DNS challenges (a Porkbun API key and secret key, or a Cloudflare API token).

## Verification status

Live-tested over SSH against an AlmaLinux 10 container: stack install, PHP, static, proxy and Node.js sites, custom nginx, logs, cron, SFTP, databases, a custom certificate and a WordPress deploy. **Not yet tried** against an Ubuntu host or with real Let's Encrypt issuance. See [Known Limitations](Known-Limitations).

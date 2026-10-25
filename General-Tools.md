# General Tools

General Tools holds standalone utilities that don't belong to a particular connection. Each tool is its own entry under **General Tools** in the sidebar, and its files open as tabs in the shared pane. It needs no account and no extra tools. You can hide it in [Settings → Modules](Settings#modules).

The ProFTPD, Hosting and Scheduler managers can also be reached from the [Cockpit](Cockpit) module, which lists them per machine.

Each tool has its own page with the full writeup; the sections below are a summary.

| Tool | What it does | Needs |
|---|---|---|
| [Mbox Browser](Mbox-Browser) | Open, search and export from `.mbox` mail archives | nothing |
| [EML Viewer](EML-Viewer) | Open a single saved `.eml` message | nothing |
| [SFTP Server Test](SFTP-Server-Test) | Load-test an SFTP server with concurrent random file operations | an SFTP login |
| [FTP Server Test](FTP-Server-Test) | The same load test for FTP and FTPS | an FTP login |
| [ProFTPD Manager](ProFTPD-Manager) | Manage cockpit-proftpd servers over SSH, with a live traffic view | SSH access with root or sudo |
| [Hosting Manager](Hosting-Manager) | Manage cockpit-hosting web servers over SSH | SSH access with root or sudo, cockpit-hosting installed |
| [Scheduler Manager](Scheduler-Manager) | Manage cockpit-scheduler automated tasks over SSH | SSH access with root or sudo, cockpit-scheduler installed |

## Mbox Browser

Opens `.mbox` mail archives (Google Takeout, Thunderbird, Apple Mail) read-only, with a sortable message list, search over headers and optionally bodies, remote images blocked, and attachment open/save and per-message `.eml` export. [Full writeup](Mbox-Browser).

## EML Viewer

Opens one saved `.eml` message in its own tab, using the same message view as the Mbox Browser. [Full writeup](EML-Viewer).

## SFTP Server Test

Runs 1 to 64 workers, each on its own SFTP connection, doing random uploads, downloads, listings, renames and deletes inside a throwaway `it-toolbox-sftp-test-…` folder, checking every download's SHA-256, with live ops/sec, latency and errors. Tests can be saved (never the password). [Full writeup](SFTP-Server-Test).

## FTP Server Test

The SFTP test for FTP, explicit FTPS or implicit FTPS, with passive or active mode. [Full writeup](FTP-Server-Test).

## ProFTPD Manager

Everything the cockpit-proftpd Cockpit page offers (setup, users with quotas, speed tiers, lock and expiry, groups, virtual directories, firewall, recent transfers) plus an opt-in **Live Traffic** view with a Disconnect action. Runs the module's own helper over SSH, or installs a bundled copy. [Full writeup](ProFTPD-Manager).

## Hosting Manager

Everything the cockpit-hosting Cockpit page offers: static, PHP, reverse-proxy, Node.js, Python and container sites, Let's Encrypt and custom SSL, databases, cron jobs, SFTP, logs, custom nginx, WordPress/Nextcloud deployment, ClamAV malware scanning and installing the stack. [Full writeup](Hosting-Manager).

## Scheduler Manager

Everything the cockpit-scheduler Cockpit page offers: the task list with create, edit, run now, enable/disable and run history with logs; a schedule picker checked by the server's systemd; notification channels (webhook, Google Chat, Healthchecks.io); and configuration backup and restore. Runs the module's own helper over SSH. [Full writeup](Scheduler-Manager).

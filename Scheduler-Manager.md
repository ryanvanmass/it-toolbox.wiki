# Scheduler Manager

Part of [General Tools](General-Tools). The Scheduler Manager manages automated tasks on servers running the **cockpit-scheduler** Cockpit module, without opening Cockpit in a browser.

## How it works

The manager connects over SSH and runs the module's own privileged helper, the same way the Cockpit page does, so both UIs share the same state: a task saved in one reads back identically in the other. If sudo needs a password you are asked for it. **SSH and sudo passwords are never saved.** If the module isn't installed on the server, install the cockpit-scheduler package first.

## Adding a server

Under **General Tools → Scheduler Manager**, double-click **Add Server…** (or right-click → **Add Scheduler Server…**) and enter the connection details; authenticate with an SSH key or your agent. Double-click a server to open its **Scheduler: <name>** tab, or right-click to **Open**, **Edit…** or **Remove** (removing only forgets the entry; nothing changes on the server). Saved servers go in `scheduler_servers.json`, with no passwords.

A server tab has three tabs: **Tasks**, **Notification Channels** and **Backup & Restore**.

## Tasks

The list shows each task's schedule, next and last run, the user it runs as, whether it is enabled, and its alerts. Right-click for **Create Task…**, **Edit…**, **Run Now**, **Enable** / **Disable**, **Run History and Logs…** and **Delete**.

- **Create Task… / Edit…** has **General**, **Advanced** and **Alerts** tabs. A task is either an inline script (with a shell menu) or an existing program. The schedule picker offers Hourly, Every N hours, Daily, Weekly, Monthly or a custom schedule, and is checked live by the server's systemd, which also shows the next runs. Advanced covers run-as user, timeout, working directory, environment, retries and a follow-up task. Alerts are chosen per channel.
- **Run History and Logs…** lists each run's result, duration and log, with **Save Log** to write a log to a file.

## Notification Channels

Add webhook, Google Chat and Healthchecks.io channels. Right-click a channel for **Edit…**, **Send Test Alert** or **Delete**.

## Backup & Restore

Export the whole configuration with or without secrets, import it with a preview and prompts for any missing URLs, and set up scheduled backups. **Back Up Now** makes a backup immediately; saved backups can be downloaded, restored or deleted.

## Verification status

Live-tested over SSH against an AlmaLinux 10 systemd container using a non-root user with a sudo password: tasks running as another user, a failing program with retries and a follow-up task, run history and logs, channels, export, import preview, backup, restore and delete. **Not tested:** the real Cockpit page side by side, alert delivery to real Google Chat or Healthchecks.io endpoints, and Windows or macOS. See [Known Limitations](Known-Limitations).

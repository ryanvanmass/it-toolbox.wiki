# Cockpit

The **Cockpit** sidebar module is one place to manage servers that run the Cockpit modules the app has managers for: [ProFTPD Manager](ProFTPD-Manager), [Hosting Manager](Hosting-Manager) and [Scheduler Manager](Scheduler-Manager). You add a machine once, and the app lists a manager for every module it finds on it, much like a GCP project's VMs and buckets in [Connection Manager](Connection-Manager). It replaces adding the same server separately to each tool, although the General Tools entries still work.

## Adding a machine

Add the machine with its name, host, SSH port, SSH user and an optional key (and, for ProFTPD, the container it runs in if any). Machines are saved in `cockpit_machines.json` **without passwords**. On the first run the app merges your existing `proftpd_servers.json`, `hosting_servers.json` and `scheduler_servers.json` into it, matching on user@host:port.

## Detecting tools

Expanding a machine for the first time logs in over SSH and checks which helpers are installed. Detection runs on expansion, not at startup, so launching the app never pops up password prompts. A machine with ProFTPD installed but no helper still shows **ProFTPD Manager (helper not installed)**, so you can install the bundled helper from there.

Double-click a tool to open its manager tab. Passwords you typed during detection (SSH or sudo) are reused, so you are asked **once per machine per session**. They are never saved. A login with no SSH key or agent now prompts for the password instead of failing with "No authentication methods available".

## Right-click a machine

**Refresh Tools**, **Open in Cockpit** (opens `https://host:9090`), **Edit…** and **Remove**.

## Verification status

Live-tested against an AlmaLinux 10 container with sshd and a sudo-with-password user: one SSH password prompt, detection listed the Scheduler and ProFTPD entries, and the Scheduler tab connected without asking again. See [Known Limitations](Known-Limitations).

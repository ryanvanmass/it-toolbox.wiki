# GL.iNet Dashboard

Connection Manager can manage **GL.iNet travel routers** running firmware 4.0 or newer. Each registered router opens a dashboard tab with its status, connected clients, WiFi networks and VPN tunnels.

## Requirement: python-glinet (not bundled)

The dashboard needs the [`python-glinet`](https://github.com/tomtana/python-glinet) library, which you install yourself:

```bash
pip install python-glinet
```

**Why it isn't included:** `python-glinet` is licensed **GPLv3+**, while IT Toolbox is Apache-2.0. Bundling it would force the combined work to be GPL-compatible, so the app treats it as an optional, separately installed dependency and never distributes it. If it isn't installed, the **GL.iNet** root doesn't appear, Settings → Integrations → *GL.iNet* says so, and the rest of the app is unaffected.

Install it into the same Python environment the app runs from. For a packaged install, that's the bundled one, and it will need reinstalling after an update (see [Installation](Installation#optional-tools)).

## Register a router

Right-click the **GL.iNet** root → **Manage Hosts…**:

| Field | Notes |
|---|---|
| **Name** | The label shown in the tree. |
| **URL** | The router's RPC endpoint, for example `https://192.168.8.1/rpc`. |
| **Username** / **Password** | Your router admin login. When editing, leave the password blank to keep the stored one. |
| **Verify SSL certificate** | Off by default, because routers normally use a self-signed certificate. Turn it on only if yours has a certificate your machine trusts. |

The password is stored **encrypted** to your SSH key, and it's only decrypted when you open a dashboard (browsing the tree never asks for a passphrase). See [Security and Data](Security-and-Data#what-is-encrypted).

## The dashboard

Double-click a router, or right-click → **Open Dashboard**.

| Tab | Shows / does |
|---|---|
| **Overview** | Uptime, LAN IP, memory used, CPU temperature, and wireless/cable client counts. |
| **Clients** | Connected devices: name, MAC, IP, online state. |
| **WiFi** | A table of networks (Main networks first, then Guest) with band, SSID and status. **Double-click** a row (or select it and click **Edit…**) to change its SSID and password. |
| **VPN** | A **read-only** list of configured tunnels (name, type, enabled/up state, routing, kill switch). You can't add, edit or toggle tunnels here. |
| **Reboot** | Reboots the router immediately, after a confirmation. |

Each action opens and closes its own short session with the router; nothing keeps a connection alive in the background.

## Known limits

- VPN configuration, and WiFi settings beyond SSID and password (channel, transmit power, mode), aren't supported.
- The field mappings were corrected against a real **GL-MT3000**. Other models and firmware versions may return differently shaped data; if a value is blank or a tab errors, please report it with your model and firmware version. The repository's `scripts/glinet_dump.py` is the diagnostic used to capture what a router actually returns.

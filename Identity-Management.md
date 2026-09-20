# Identity Management

Identity Management lets you browse your **JumpCloud** directory (devices and users) from inside IT Toolbox. It is designed as the first of a small collection of identity-provider integrations: the sidebar tree lists *Providers*, with JumpCloud as the first, so a second provider later is a new entry rather than a rebuild.

It needs no Google account. It needs a JumpCloud **API key**.

## Set up the API key

1. In the JumpCloud Admin Portal, open your account menu (your initials) → **My API Key**. API access has to be enabled for your organisation first, by an administrator with the Billing role.
2. In IT Toolbox, open **Settings → Integrations → JumpCloud** and click **Set JumpCloud API Key…**.
3. Paste the key (it starts with `jca_`) and click **Test Connection** to confirm it works, then save.

The key is stored **encrypted to your SSH key**, not as plaintext. See [Security and Data](Security-and-Data#what-is-encrypted). Because of that you need an SSH key pair (by default one in `~/.ssh`), and if your private key has a passphrase you'll be asked for it when the key is used.

## Browsing

Select **Identity Management** in the sidebar and expand **Providers → JumpCloud**.

- Select **Devices** or **Users** to see the full table.
- Use the **search box** to filter rows as you type.
- Select a row to see its **detail panel**.
- Right-click → **Refresh** to reload from JumpCloud.

**Device details:** hostname, status, OS version, architecture, serial number, agent version, remote IP, last contact, enrolment date and description. Some fields are only filled in after a second request for that one device, so you may briefly see *Loading…*.

**User details:** email, first and last name, and job title (plus the fields shown in the table).

## What it doesn't do

This module is **read-only**. Deliberately out of scope:

- Password reset and account unlock, and device MFA settings. The maintainers found no confirmed public JumpCloud API for them.
- Remote Assist. It's a WebRTC feature with no documented public API for launching or embedding, and a deep-link shortcut that briefly existed was removed. (Older README text still mentions it.)

## Verification status

Per the maintainers' notes, this module has been unit-tested against mocked responses but **not confirmed against a real JumpCloud organisation**. The exact JSON field names, the pagination parameters, and whether the endpoints used are still on JumpCloud's v1 API (versus the newer v2, which has a different response shape) are best-effort. A wrong field name doesn't produce an error; it produces an **empty value**. If columns are blank for data you know exists in JumpCloud, that's the likely cause, and a report would be very welcome. See [Known Limitations](Known-Limitations).

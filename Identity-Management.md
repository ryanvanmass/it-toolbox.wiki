# Identity Management

Identity Management lets you browse identity providers from inside IT Toolbox. The sidebar tree lists *Providers*:

- **JumpCloud**: your directory's devices and users. Needs a JumpCloud **API key**.
- **GCP**: your Google Cloud projects and who has access to each one (IAM). Needs a gcloud sign-in.

Each provider works on its own, so you can use JumpCloud without a Google account and GCP without a JumpCloud key.

## Set up the API key

1. In the JumpCloud Admin Portal, open your account menu (your initials) → **My API Key**. API access has to be enabled for your organisation first, by an administrator with the Billing role.
2. In IT Toolbox, open **Settings → Integrations → JumpCloud** and click **Set JumpCloud API Key…**.
3. Paste the key (it starts with `jca_`) and click **Test Connection** to confirm it works, then save.

The key is stored **encrypted to your SSH key**, not as plaintext. See [Security and Data](Security-and-Data#what-is-encrypted). Because of that you need an SSH key pair (by default one in `~/.ssh`), and if your private key has a passphrase you'll be asked for it when the key is used.

## Browsing JumpCloud

Select **Identity Management** in the sidebar and expand **Providers → JumpCloud**.

- Select **Devices** or **Users** to see the full table.
- Use the **search box** to filter as you type. Devices match on **name or serial number**, both in the tree and in the table.
- Select a row to see its **detail panel**. Every value there can be selected with the mouse and copied.
- Right-click → **Refresh** to reload from JumpCloud.

**Device details:** hostname, status, OS version, architecture, serial number, **recovery key** (the disk-encryption key JumpCloud has escrowed for the device, or *Unavailable*), **bound users**, agent version, remote IP, last contact, enrolment date and description. Bound users are listed in a small table with name, username and permission level (**Administrator** or **Standard**). Some fields are only filled in after a second request for that one device, so you may briefly see *Loading…*.

> The recovery key is shown in plain text to anyone who can open this panel with your API key. Treat the screen accordingly.

**User details:** email, first and last name, job title, department, whether the account is activated or suspended, whether MFA is configured, and when it was created.

## Browsing GCP

Sign in to Google Cloud first at **Settings → Integrations → gcloud** (the same sign-in Connection Manager uses; see [Getting Started](Getting-Started#sign-in-to-google-cloud)). Then expand **Providers → GCP → Projects**.

- The **Projects** table lists every project your account can see (name and project ID). The search box filters projects too.
- Select a project to see **who has access to it**: a table of **Principal**, **Type** (user, group, service account or domain) and **Role**. Roles are shown by their readable title where Google provides one.
- **Filter by principal or role…** above that table narrows it, for example to one person or to everyone with an Owner role.
- Right-click the GCP root → **Refresh** to reload, or **Sign out**.

Reading a project's IAM policy needs permission to do so on that project (for example the *Security Reviewer* or *Viewer* role). A project you can't read shows an error rather than an empty table.

## What it doesn't do

This module is **read-only**: it can't change JumpCloud records or GCP IAM bindings. Deliberately out of scope:

- Password reset and account unlock, and device MFA settings. The maintainers found no confirmed public JumpCloud API for them.
- Remote Assist. It's a WebRTC feature with no documented public API for launching or embedding, and a deep-link shortcut that briefly existed was removed. (Older README text still mentions it.)

## Verification status

- **JumpCloud:** device search by serial, the recovery key, bound users and their permission level have been **checked against a real JumpCloud organisation**. The rest of the fields are unit-tested against mocked responses. A wrong field name doesn't produce an error; it produces an **empty value**, so if a field is blank for data you know exists in JumpCloud, that's the likely cause, and a report would be very welcome.
- **GCP:** unit-tested against mocked Google responses. The maintainers' notes don't record a run against a real project yet.

See [Known Limitations](Known-Limitations).

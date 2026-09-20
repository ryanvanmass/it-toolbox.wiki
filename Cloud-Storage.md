# Cloud Storage

Cloud Storage is a graphical front end for [**rclone**](https://rclone.org). You configure *remotes* (rclone's word for a storage location) and browse them, without a GCP account. Remote setup works for any of rclone's backends (S3, SFTP, WebDAV, Google Drive, Dropbox, OneDrive, local disk, and dozens more).

## Requirement

The **`rclone` CLI** must be installed. See [rclone.org/downloads](https://rclone.org/downloads/). Without it the module shows a placeholder row instead of your remotes, and **Settings → Integrations → rclone** reports it as not found.

If rclone is installed somewhere unusual, point the app at it: right-click **Cloud Storage** in the sidebar (or use Settings) → **Set rclone Location…**. **Use rclone from PATH** clears the override. Settings also has **Download rclone…**, which fetches the current build for your platform from `downloads.rclone.org` so you don't have to install it separately.

## Add a remote

Right-click the **Remotes** root → **Add Remote…**:

1. Give the remote a **name** and choose its **type** from the filterable list of backends.
2. Fill in the form. It is generated from rclone's own description of that backend, so every backend gets a correct form with no hand-built screens: dropdowns for fixed choices, masked fields for secrets, checkboxes for yes/no, plain text otherwise. Rarely used options are tucked behind an **advanced** checkbox.
3. Some backends (mainly those using OAuth, such as Google Drive) need one more interactive step after the fields. The dialog continues through those questions until rclone reports the remote is complete.

New remotes appear under **Remotes**. Right-click a remote → **Remove** to delete it, or **Refresh** the list to re-read rclone's config.

## Browse a remote

**Double-click** a remote, or right-click → **Browse**, to open it in a tab.

| Control | What it does |
|---|---|
| Breadcrumb buttons | Jump to any parent folder. The first button (the remote's name) goes to the root. |
| **Up** | Go up one folder. |
| **Refresh** | Reload the current folder. |
| Double-click a folder | Open it. |
| Double-click a file | Download it (you choose where to save it). |
| **Upload ▾** | **Upload Files…** or **Upload Folder…** into the current folder. |
| Right-click an entry | **Download** (files) or **Delete** (files and folders, after a confirmation that says it can't be undone). |

Operations run in the background, so the tab stays responsive during long transfers.

## Cloud Storage vs. the GCS bucket browser

Connection Manager's bucket browser (under a GCP project) is **read-only**. For upload and delete on Google Cloud Storage, add a Google Cloud Storage remote here. rclone can also reach buckets in other clouds.

## Verification status

The maintainers verified this end to end against a **local-filesystem rclone remote** on Linux, including creating a remote through the real form, listing, navigating, and downloading. Not yet confirmed on real infrastructure: connecting to an actual network backend (S3, SFTP server, and so on), completing a full OAuth sign-in (the multi-step protocol was confirmed to progress, not carried through a real browser authorisation), and running on Windows (expected to work, since the module only calls the cross-platform `rclone` binary). See [Known Limitations](Known-Limitations).

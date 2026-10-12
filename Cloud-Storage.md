# Cloud Storage

Cloud Storage is a graphical front end for [**rclone**](https://rclone.org). You configure *remotes* (rclone's word for a storage location), browse them, and mount them as local folders, without a GCP account. Remote setup works for any of rclone's backends (S3, SFTP, WebDAV, Google Drive, Dropbox, OneDrive, local disk, and dozens more).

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
| **Search this folder** | Filter the current folder's listing by name as you type (case-insensitive, any part of the name). **Ctrl+F** jumps to it. It stays applied when you Refresh and clears when you open another folder. It only searches the folder you're in, not subfolders. |
| Double-click a folder | Open it. |
| Double-click a file | Download it (you choose where to save it). |
| **Upload ▾** | **Upload Files…** or **Upload Folder…** into the current folder. |
| Right-click an entry | **Download** (files) or **Delete** (files and folders, after a confirmation that says it can't be undone). |

Operations run in the background, so the tab stays responsive during long transfers. Each one reports in the window's **status bar** (bottom left): what's running (for example *Uploading report.pdf to gdrive:Docs…* or *Mounting gdrive…*), then a short result for a few seconds before it returns to *Ready*. Loading remotes, listing folders, downloads, uploads, deletes, mounting, unmounting and removing remotes all show there. While a **download** runs, a progress bar with a percentage also appears at the right of the status bar; it disappears when the download finishes or fails. Downloads no longer have a five-minute overall limit (large files can take longer); rclone's own idle timeout still ends a stalled transfer, and a failure shows rclone's own message.

## Mount a remote locally

Right-click a remote → **Mount Locally** to use it like a normal folder in your file manager and other apps.

- **Linux and macOS:** it mounts at `~/CloudMounts/<remote name>`.
- **Windows:** it mounts on the first free drive letter, counting down from **Z:**.

While it's mounted the remote shows as **`name (mounted)`** (hover for the path), and its menu offers **Open Mounted Folder** and **Unmount**.

Things to know:

- **It needs a FUSE layer**, which your OS may not have: `fuse3` on Linux, **macFUSE** or **FUSE-T** on macOS, **[WinFsp](https://winfsp.dev/rel/)** on Windows. If it's missing, the app tells you which one to install instead of trying.
- **Saving a file uploads it in the background, after you close it.** Unmounting waits for those uploads to finish first, and the remote shows *finishing uploads…* meanwhile (the status bar says so too), so don't worry if Unmount takes a few seconds after a big save.
- **Mounts last only as long as the app.** Quitting IT Toolbox unmounts everything (waiting up to 60 seconds for pending uploads). Removing a mounted remote unmounts it first.

## Cloud Storage vs. the GCS bucket browser

Connection Manager's bucket browser (under a GCP project) is **read-only**. For upload and delete on Google Cloud Storage, add a Google Cloud Storage remote here. rclone can also reach buckets in other clouds.

## Verification status

The maintainers verified this end to end against a **local-filesystem rclone remote** on Linux, including creating a remote through the real form, listing, navigating, and downloading. **Mounting** was live-tested on Fedora (mount, read, a throttled write, and an unmount that waited for the upload to complete); it hasn't been run on real macOS or Windows yet. Not yet confirmed on real infrastructure: connecting to an actual network backend (S3, SFTP server, and so on), completing a full OAuth sign-in (the multi-step protocol was confirmed to progress, not carried through a real browser authorisation), and running on Windows (expected to work, since the module only calls the cross-platform `rclone` binary). See [Known Limitations](Known-Limitations).

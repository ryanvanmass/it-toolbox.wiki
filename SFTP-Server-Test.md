# SFTP Server Test

Part of [General Tools](General-Tools). The SFTP Server Test puts load on an SFTP server: it opens several connections at once and keeps each one busy with random file operations until you stop it, while showing live throughput, latency and errors. Use it to check how a server copes with many simultaneous users, to compare two servers, or to catch a server that corrupts files under load.

The [FTP Server Test](FTP-Server-Test) is the same tool for FTP and FTPS.

## Running a test

1. Under **General Tools → SFTP Server Test**, double-click **New Test…** (or right-click and choose **New SFTP Server Test…**). A test tab opens, prefilled with the server details from your last test.
2. Fill in the **Server** box:
   - **Host**, **Port** (22 by default) and **Username**.
   - A **Password**, or a **Private key** (click **Browse…**).
   - **Test in folder**: where on the server to work. Leave it empty to use the login's home folder.
3. Set up the **Test** box:
   - **Concurrent actions**: how many workers to run, from 1 to 64. Each one uses **its own SFTP connection**.
   - **Min file size** and **Max file size**, in KB, MB or GB (1 KB to 1 MB by default). Each upload picks a random size in that range.
   - **Delete the test folder when finished** (on by default).
4. Click **Start Test**. Click **Stop** to end it; workers finish the operation they are in the middle of, then the test folder is cleaned up.

You can open several test tabs and run them at the same time, for example against two servers.

If the server's host key isn't known yet, you get the same fingerprint prompt as an `ssh` client. Accepting it adds the key to `~/.ssh/known_hosts`.

## What the workers do

Each worker does a weighted random walk of **uploads, downloads, listings, stats, renames, mkdirs and deletes**. Transfers make up most of the mix. A worker keeps at most 50 files and 10 sub-folders of its own, swapping uploads for deletes past that, so a long test doesn't slowly fill the disk.

- **Your data isn't touched.** Everything happens inside a new `it-toolbox-sftp-test-<timestamp>-<random>` folder, with a sub-folder per worker so workers never race each other.
- **Integrity is checked.** Every download is compared with the SHA-256 of what that worker uploaded, so a server that silently truncates or corrupts files shows up as errors instead of passing.
- **Dropped connections are counted, not fatal.** A lost connection counts as an error and that worker reconnects after a couple of seconds.

## Reading the results

The tab refreshes twice a second:

- **Summary:** elapsed time, ops/sec, total operations, errors, bytes uploaded and downloaded, and how many workers are connected.
- **Per-operation table:** for each operation, the count, errors, ops/sec, and average and maximum latency. Connection attempts are listed separately.
- **Recent Errors:** the latest failures with the operation and the server's message.

The status bar shows the test while it runs.

## Saved tests

- **Save Test…** stores the current settings under a name. Saved tests are listed under **SFTP Server Test** in the sidebar; double-click one to open it in a new tab. Right-click to **Open**, **Rename…** or **Delete…**.
- The last settings you used prefill the next new tab.
- **Passwords are never saved.** Settings live in `sftp_server_test.json` and `sftp_server_test_configs.json` (see [Security and Data](Security-and-Data)).

## Verification status

Tested against a real OpenSSH server. See [Known Limitations](Known-Limitations).

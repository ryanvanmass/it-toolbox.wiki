# FTP Server Test

Part of [General Tools](General-Tools). The FTP Server Test is the [SFTP Server Test](SFTP-Server-Test) for FTP and FTPS servers. It uses the same engine, so the setup, the random mix of operations, the integrity checks, the live numbers, the cleanup and the saved tests all work the same way. This page covers only what is different; read the SFTP page for the rest.

## Starting a test

Under **General Tools → FTP Server Test**, double-click **New Test…**. The **Server** box asks for host, port (21 by default), username and password, plus two FTP-specific settings:

- **Encryption:**
  - **None (plain FTP)**, the default.
  - **Explicit FTPS (AUTH TLS)**: the connection is upgraded to TLS after connecting, on the normal port.
  - **Implicit FTPS**: TLS from the first byte, usually on port 990. Choosing it moves the port to 990 if it was still on 21, and back again.

  Both FTPS modes encrypt the file transfers as well as the login. **The server's certificate is not verified**, the same as in the FTP file browser.
- **Passive mode** (on by default). Untick it for active mode, where the server connects back to your computer for every transfer. That only works with no NAT router or firewall in between.

There is no private-key option, since FTP logs in with a password. The password is **never saved** with a test.

## How it differs from the SFTP test

- Each worker uses its own FTP connection inside a fresh `it-toolbox-ftp-test-…` folder that is removed afterwards.
- A **421** reply (server closing the connection), a **530** reply (no longer logged in), or any socket or TLS error makes the worker reconnect. Other 4xx/5xx replies count as errors on a connection that is still usable.
- Servers without the `MLSD` listing command (vsftpd, IIS) are handled with a `LIST` fallback.
- Saved tests and last settings go in `ftp_server_test_configs.json` and `ftp_server_test.json`.

## Verification status

Tested with plain FTP and FTPS against a local pyftpdlib server (no errors, test folders cleaned up). **Not yet tried against other FTP server products.** See [Known Limitations](Known-Limitations).

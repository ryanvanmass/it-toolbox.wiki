# EML Viewer

Part of [General Tools](General-Tools). The EML Viewer opens a single saved `.eml` email message in its own tab, showing its headers, body and attachments. Use it for a message someone sent you as a file, one exported from a ticketing system, or one saved from the [Mbox Browser](Mbox-Browser).

It uses the same message view as the Mbox Browser, so a message looks and behaves the same in both.

## Opening a file

- Double-click **Open EML File…** under **General Tools → EML Viewer** in the sidebar, or right-click **EML Viewer** and choose it from the menu.
- Recently opened files are listed under **EML Viewer**. Double-click one to reopen it; a file that has moved or been deleted shows greyed out. Right-click to remove one from the list or clear the list.
- Opening a file that already has a tab switches to that tab.

Files are opened **read-only**. Windows (CRLF) line endings and a leading mbox `From ` line are tolerated, so a message cut out of an mbox by hand still opens.

## Reading the message

- HTML mail is rendered **without loading remote images**, so opening a message doesn't tell the sender you read it.
- **Double-click an attachment** to open it in your system's default app, from a temporary copy. Programs and scripts ask for confirmation first.
- Right-click an attachment → **Open** or **Save Attachment…**.

## Verification status

Covered by unit tests and an offscreen render, the same as the Mbox Browser. See [Known Limitations](Known-Limitations).

# General Tools

General Tools holds standalone utilities that don't belong to a particular connection. Each tool is its own entry under **General Tools** in the sidebar, and its files open as tabs in the shared pane. It needs no account and no extra tools. You can hide it in [Settings → Modules](Settings#modules).

The first tool is the **Mbox Browser**.

## Mbox Browser

Opens `.mbox` mail archives so you can look through them without importing them into a mail client. Examples include a Google Takeout export, Thunderbird's local folders or an Apple Mail export. Files are opened **read-only**; the app never changes them.

### Opening a file

- Double-click **Open Mbox File…** under **Mbox Browser** in the sidebar, or right-click **General Tools** or **Mbox Browser** and choose **Open Mbox File…**. The file picker shows `.mbox`, `.mbx` and `.mbs` files (or *All files*).
- The 10 most recently opened files are listed under **Mbox Browser**. Double-click one to reopen it. A file that has moved or been deleted shows greyed out.
- Opening a file that already has a tab just switches to that tab.
- Right-click a recent file → **Remove from List**, or right-click **Mbox Browser** → **Clear Recent Mbox Files**.

A large archive takes a while to index. Progress shows in the tab and the status bar, and searching is enabled once indexing finishes.

### Browsing and searching

- The message list has **Date**, **From** and **Subject** columns, newest first. Click a column header to sort by it. A file icon marks messages with attachments.
- The **search box** filters as you type, matching subject, sender, recipients and date. Tick **Search message bodies** to also search the message text. Body search runs in the background, so it's slower on big files.
- Selecting a message shows it below the list. HTML-only mail is rendered **without loading remote images**, so opening a message doesn't contact the sender's servers.

### Attachments and saving

- **Double-click an attachment** to open it in your system's default app for that file type, from a temporary copy. Programs and scripts ask for confirmation first, because opening them runs them on your computer.
- Right-click an attachment → **Open** or **Save Attachment…**.
- Right-click a message in the list → **Save Message as .eml…** to export that one message, for example to open it in a mail client or attach it to a ticket.

### Verification status

Covered by unit tests, and checked by rendering the app headless (offscreen). It has **not been tried against a very large real-world archive**. See [Known Limitations](Known-Limitations).

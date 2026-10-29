# Getting Started

A ten-minute tour: find your way around, sign in to Google Cloud, and open your first session. If you haven't installed the app yet, start with [Installation](Installation).

## The window

- **Left sidebar, top:** the list of modules (Connection Manager, Shell Launcher, Cloud Storage, General Tools, Identity Management, Settings). Any of them except Settings can be hidden in [Settings → Modules](Settings#modules).
- **Left sidebar, below:** the selected module's own navigation, nested under it. For Connection Manager that's the connection tree; for Settings it's the category list.
- **Main area, top:** the module's header or working area.
- **Look:** the app follows the system light/dark setting (change it in [Settings → Appearance](Settings#appearance)). Each sidebar module has an icon, and a module shows a short hint until a session is open. The embedded terminal is always dark.
- **Main area, bottom:** one **shared tab pane**. Terminals, RDP and SPICE sessions and file browsers from *any* module open here as tabs, and stay open while you switch modules. Close a tab with its ✕. Closing an RDP/SSH/SPICE tab ends that session. Right-click an RDP or terminal tab for **Run Automation**, which types a saved script into it (see [Settings → Automations](Settings#automations)).

**Right-click a module's name** in the sidebar for module-wide actions (for example Connection Manager offers *Set Default Username…* and *View Active Sessions…*).

## Sign in to Google Cloud

Signing in happens in **Settings**, not on the Connection Manager screen.

1. Install the gcloud CLI if you haven't ([Installation](Installation#optional-tools)).
2. Open **Settings → Integrations → gcloud** and click **Sign In…**. Your browser opens for the normal Google sign-in.
3. When it finishes, the section shows **Signed in as you@example.com**.

The app also picks up an existing gcloud login at launch, so if you're already signed in with the CLI you'll see the status straight away.

## Choose your projects

The first time you sign in, a dialog asks which GCP projects to show. Accounts can have hundreds of projects, and loading all of them makes the tree slow, so pick the ones you actually use. Change the selection any time: right-click the **GCP** root in the tree → **Select Projects…**. (The list is re-fetched each time, so newly created projects appear.)

## Open a session

1. In Connection Manager's tree, expand **GCP → your project → VMs**.
2. **Double-click** a VM. Windows VMs open RDP and Linux VMs open SSH, decided from the VM's boot disk. If the OS can't be detected, the app uses your **Default Double-Click Action** from [Settings](Settings#double-click-action) (ask each time, RDP, or SSH).
3. Or **right-click** the VM for the full menu: *Connect via RDP / SSH / SFTP*, power actions, *Set Password…*, *Upload Public Key…*.

Things that may prompt you:

- **RDP** asks for the password unless the VM has saved RDP credentials. **Set Password…** saves the new login automatically, and **RDP Credentials…** lets you enter one yourself ([details](Connection-Manager#saved-rdp-credentials)). A password you type into the prompt is not saved.
- **SSH** connects as your **default username** (set it via right-click on *Connection Manager* → *Set Default Username…*). If your key isn't authorised on the VM yet, use *Upload Public Key…* first.

See [Connection Manager](Connection-Manager) for the details of each action.

## Other things to try

- **Shell Launcher:** double-click any shell to get a local terminal tab. No setup. See [Shell Launcher](Shell-Launcher).
- **Manual connections:** add your own RDP/SSH/SFTP/FTP targets under the *Manual* root. See [Manual Connections and SFTP](Manual-Connections-and-SFTP).
- **Cloud Storage:** point it at any rclone remote. See [Cloud Storage](Cloud-Storage).
- **Preferences:** RDP resolution, keyboard layout, terminal font size. See [Settings](Settings).

## If something isn't showing up

The tree only shows connection families it can use. If a root such as **QEMU** or **GL.iNet** is missing, or **GCP** never appears, it's almost always a missing tool or not being signed in. [Troubleshooting](Troubleshooting) has a checklist.

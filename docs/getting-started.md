# Getting started with NBNote

[Overview](../README.md) · [Examples](examples.md) · [Deutsch](de.md)

## Open the app

Read the [terms of use](terms-en.md) and [privacy information](https://nbits.app/privacy/#nbnote) before downloading. When a release is available, choose the Windows installer or Linux AppImage under [Releases](https://github.com/NBits-App/NBNote/releases) and get its matching `.sha256` file. Compare the SHA-256 checksum using `Get-FileHash` in PowerShell or `sha256sum` on Linux. Do not run a file if they differ.

On Windows, run the installer. On Linux, make the AppImage executable and launch it. No account is needed for local notes.

## Make your first note

1. Create a new note. Write a heading with the pen or add a text box.
2. Save it with **Ctrl+S** and choose a name and a folder you can find again. Your document is a single `.nbnote` file.
3. Add a PDF or picture and write beside it. Zoom out to see the whole page. Use a split view to keep a reference visible while you work elsewhere.
4. Save, close and reopen the file before you rely on it. Export a PDF for readers who do not use NBNote. Keep the original for editing.

## Protect your work

Use **Save a copy…** for an open note. Save and close it before copying or moving it in a file manager. A local recovery draft may be newer than the file. If you see a save error, keep the note open and try saving a copy to a writable local folder. Never overwrite your only working copy when resolving a conflict.

Keep backups outside the application folder. Back up your notes and profile before updating. Review the release notes for format changes before going back.

Choose a mode under **Settings → General → Updates**.

- **Notify** is the default. NBNote checks GitHub at startup, including the first launch. A short message in the status bar says so the first time. Clicking the update arrow downloads and verifies the package, then starts installation with a restart.
- **Manual only** prevents automatic requests. Use **Help → Check for updates** to check on demand.
- **Install automatically at startup** downloads and installs verified updates at launch. If work is already in progress, the update can be started manually later.

Hiding the arrow does not change the mode. Closing NBNote normally never installs updates. Cancelling a save prompt cancels the update. The former install-on-exit option becomes notification only.

Web previews contact the destination website. On Linux, run `./NBNote-Linux-x64.AppImage --nbnote-cli --help` to access the bundled CLI.

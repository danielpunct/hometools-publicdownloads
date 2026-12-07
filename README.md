# Photo Backup for Windows

This repository hosts **compiled Windows downloads only**. Application source
code, photos, backups, device keys and personal settings are not published here.

## Install

1. Open this repository's **Releases** page and choose the latest release.
2. Download `PhotoBackup-Windows-Setup-<build>.zip`.
3. Extract the entire ZIP into a folder, then double-click `Install.cmd`.

No GitHub account, access token, Flutter or Visual Studio is required.
The installer checks the build checksum and creates a desktop shortcut.
Early builds may show Windows reputation warnings because the app is not yet
Authenticode-signed. Use only downloads from this official repository.

## Update

Choose **Update Windows** inside Photo Backup. The app verifies the update's
signature and checksum before installation, and offers to restart when no backup
is running. Pairing and destination settings are kept. Keep `Rollback.cmd` and
the installation bundle if you want to return to the previous installed build.

A version installed before public updates were enabled must be updated once
using the setup ZIP above.

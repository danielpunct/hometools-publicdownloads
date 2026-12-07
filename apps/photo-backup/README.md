# Photo Backup

Windows x64 builds use tags `photo-backup-windows-x64-<build>`.
A build will appear in Releases after the publishing workflow is activated.

## Install once

Download `PhotoBackup-Windows-Setup-<build>.zip` from a Photo Backup release.
Extract the complete ZIP and double-click `Install.cmd`. No account, token,
Flutter, Git or Visual Studio is required. The installer checks the checksum.
Early builds are not Authenticode-signed; Windows may show reputation warnings.

## Update

Use **Update Windows** in the app. It verifies the signature, app identity,
platform, channel and checksum, then offers to restart when backups are idle.
Pairing and settings are preserved. Keep the setup bundle's `Rollback.cmd` to
return to the previous installed build.

Older builds without this update configuration need one manual installation.

Feed: `feeds/photo-backup/windows/x64/stable.json` (created on first publication).
Photos and backup content never pass through this repository.

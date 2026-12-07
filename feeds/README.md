# Update feed conventions

- One feed per app, platform, architecture and channel:
  `feeds/<app-id>/<platform>/<architecture>/<channel>.json`.
- Versioned releases: `<app-id>-<platform>-<architecture>-<build>`.
- Do not use the repository-wide latest release as an application update feed.
- Publish all release assets first; only then update that app's feed atomically.
- Feeds contain signed metadata, never credentials. Clients pin their app's
  verification key and validate app ID, platform, architecture and channel.
- Use separate signing keys, installation storage and rollback paths per app.
- A feed must not be repointed to an older build or another app's release.

Photo Backup uses an Ed25519 envelope with base64 `payload` and `signature`.
Its signed payload includes `appId: photo-backup`, `channel: stable`,
`platform: windows`, `architecture: x64`, numeric `buildId`, ZIP name,
SHA-256, byte size and expected EXE name. A missing feed means no build has been
published yet; never substitute another app's feed.

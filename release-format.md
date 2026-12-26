# Release Format v1 (Windows x64)

This contract applies to native Windows games and the Unreal-based launcher. Each project has a separate public, release-only GitHub repository. The publisher may retain source in a private repository or local workspace.

The public GitHub Release must contain `release.json` and the declared `.zip` payload. Release tags use `vMAJOR.MINOR.PATCH` (optionally a semantic-version prerelease suffix). The manifest version must match its release tag, and the game ID must match the catalog entry. The launcher requires the exact public repository, Windows x64 platform, executable relative path, payload filename, SHA-256 digest, and byte length.

```json
{
  "schemaVersion": 1,
  "id": "example-game",
  "version": "1.0.0",
  "platform": "windows-x64",
  "package": {
    "asset": "example-game-1.0.0-windows-x64.zip",
    "sha256": "<64 hexadecimal characters generated from final package>",
    "bytes": 12345
  },
  "entrypoint": "ExampleGame.exe"
}
```

This is an illustrative manifest, not a published or installable build. The `release.json` asset, executable, and payload must be validated independently before publication.

## Client safety and behavior

- The app accepts catalog repositories belonging to the approved `UserID10T` publisher. It fetches public GitHub metadata without embedding credentials; use caching and rate-limit-aware retry.
- Release metadata is data, never shell code. Resolve the declared asset against release metadata and validate it before extracting or launching anything.
- Verify SHA-256 and exact byte count before extraction. Reject absolute paths, traversal, device paths, alternate data streams, symlinks, reparse points, and ambiguous case/path collisions. Enforce configured compressed and unpacked size limits and entry-count limits.
- Stage a validated release under a new version directory and promote it only after validation. Never overwrite the running application or the last usable installation. Failed downloads/updates leave the working version untouched.
- Launch only the verified relative executable within the selected installation root. Do not execute post-install scripts or commands from a manifest. Require intentional Play action; never auto-run downloaded executables.
- Stable channel excludes draft and prerelease builds. Preview channel may explicitly select published prerelease builds. No auto-upgrade across incompatible platform or schema values.
- A separate updater performs launcher self-upgrades; it cannot replace the running launcher process in place. Package integrity and safe recovery must be tested before enabling this feature.
- A checksum protects transport integrity, not publisher compromise. Authenticity protection (publisher signatures, verification keys and rotation) is required before broad public automatic-update deployment.

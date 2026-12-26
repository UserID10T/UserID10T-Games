# UserID10T Games

The public game catalog for the independent UserID10T Games launcher. This repository is intentionally separate from the UserID10T website, Arcade services, and game source repositories.

The launcher reads `catalog.json` and discovers stable or preview builds through the listed games' GitHub Releases. Games appear here only after their release repository and a launchable build have been reviewed and publicly published.

## Catalog entry

Each game entry has a stable `id`, display `title`, `description`, public GitHub `repository`, and `manifestAsset`. Optional `artworkUrl` and `previewUrl` must be HTTPS URLs belonging to the public publisher's approved GitHub release assets. The `games` array is initially empty: no unreleased game is advertised.

See [release-format.md](release-format.md) for the distribution contract. Downloadable binaries belong in each game's Releases tab, not in this repository.

## Publish a new title

1. Prepare and internally test a packaged Windows x64 build.
2. Create an independent public release-only repository named `<Game>-Releases`.
3. Prepare the ZIP and `release.json` using the release contract. Compute SHA-256 and exact size from the final ZIP.
4. Create a draft GitHub Release for the matching version tag, attach both files, and inspect the assets and release notes.
5. Publish only after explicit release approval. Check that the public release downloads without authentication.
6. Add the title to `catalog.json`, validate, review the diff, and publish the catalog change.

Source code, private build outputs, credentials, personal information, and internal development files must never be included in release assets.

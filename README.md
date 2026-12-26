# Arrow Escape level content

- `levels/levels-vX.Y.Z.json`: one level pack per version. Never edit a published pack; add a new version instead.
- `manifest.json`: points the game at the current pack.

This repository must stay public: the game downloads from `raw.githubusercontent.com` without signing in.

Manifest URL:
`https://raw.githubusercontent.com/sapanzaveri/QyentraLabsConfiguration/main/arrow-escape-content/manifest.json`

## Publishing new levels

1. Add the full pack (old and new levels together) as `levels/levels-vX.Y.Z.json`. Its `contentVersion` must be `X.Y.Z`, higher than the version players have, and its `levelCount` must match the number of levels.
2. Run `shasum -a 256 levels/levels-vX.Y.Z.json`.
3. Update `contentVersion`, `publishedAt`, `levelCount`, `levelPackUrl` and `sha256` in `manifest.json`. Raise `minimumAppVersionCode` only if the levels need a newer app.
4. Push, then open the manifest URL in a browser and check that it shows the new version. GitHub can take a few minutes.
5. In Firebase Remote Config, set `levels.contentVersion` in `app_config` to `X.Y.Z` and publish.

Do step 5 last. The game downloads only when that version is higher than its own and equals the manifest's version. Completed levels are kept, but unfinished games restart after an update.

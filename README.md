# WitNit apps

Downloads for WitNit apps. Every release is a [GitHub Release](https://github.com/gn-maker/witnit-apps/releases) in this repository.

## Apps

| App | Platform | Requires | Latest | Download |
|---|---|---|---|---|
| Ribbon: local-first bookmark manager | macOS | macOS 14 (Sonoma) or later | 1.0 | [Ribbon-1.0-macos.dmg](https://github.com/gn-maker/witnit-apps/releases/download/ribbon/macos/v1.0/Ribbon-1.0-macos.dmg) ([notes](https://github.com/gn-maker/witnit-apps/releases/tag/ribbon/macos/v1.0)) |

Each download links to a specific release. GitHub's "Latest release" marker is
one per repository, so it can't point at the newest version of every app.

## How releases are named

- **Tag:** `<app>/<platform>/v<version>`, for example `ribbon/macos/v1.0`. Each
  app and platform has its own version history.
- **File:** `<App>-<version>-<platform>.<ext>`, for example `Ribbon-1.0-macos.dmg`.
- **Checksum:** every release's notes include the SHA-256 of each file.

## Checking a download

On macOS, the app is signed with a Developer ID certificate and notarized by
Apple, so it opens without a warning. To check the file itself:

```sh
shasum -a 256 Ribbon-1.0-macos.dmg    # compare with the checksum in the release notes
```

# Witnit apps

Downloads for Witnit apps. Mac builds are [GitHub Releases](https://github.com/gn-maker/witnit-apps/releases) in this repository; apps that are also in the Mac App Store or the Microsoft Store link to their Store page.

## Apps

| App | Platform | Requires | Latest | Download |
|---|---|---|---|---|
| Ribbon: local-first bookmark manager | macOS | macOS 14 (Sonoma) or later | 1.0 | [Mac App Store](https://apps.apple.com/us/app/bookmark-ribbon/id6838040513?mt=12) or [Ribbon-1.0-macos.dmg](https://github.com/gn-maker/witnit-apps/releases/download/ribbon/macos/v1.0/Ribbon-1.0-macos.dmg) ([notes](https://github.com/gn-maker/witnit-apps/releases/tag/ribbon/macos/v1.0)) |
| Bookmark Ribbon: local-first bookmark manager | Windows | Windows 10 (1809) or later | 1.0 | [Microsoft Store](https://apps.microsoft.com/detail/9P63GJKDT5VR?mode=direct) |
| TreeMark: folder compare and sync | macOS | macOS 14.0 or later | 1.0 | [TreeMark-1.0-macos.dmg](https://github.com/gn-maker/witnit-apps/releases/download/treemark/macos/v1.0/TreeMark-1.0-macos.dmg) ([notes](https://github.com/gn-maker/witnit-apps/releases/tag/treemark/macos/v1.0)) |

Each Mac download links to a specific release. GitHub's "Latest release" marker is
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

# ClueCard downloads

Public host for **ClueCard** desktop installers (source stays in the private monorepo).

| Asset | Platform | First-run |
|---|---|---|
| [ClueCard-latest-mac.dmg](https://github.com/sarawagirahul/ClueCard-downloads/releases/latest/download/ClueCard-latest-mac.dmg) | macOS Apple Silicon | `xattr -cr /Applications/ClueCard.app` or Open Anyway |
| [ClueCard-latest-win.exe](https://github.com/sarawagirahul/ClueCard-downloads/releases/latest/download/ClueCard-latest-win.exe) | Windows x64 | SmartScreen → More info → Run anyway |

Site env:

```text
NEXT_PUBLIC_DOWNLOADS_BASE_URL=https://github.com/sarawagirahul/ClueCard-downloads/releases/latest/download
```

Builds are **unsigned** until Developer ID / Authenticode land.

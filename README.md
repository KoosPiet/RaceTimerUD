# RaceTimer Update Host

This public repository hosts **release binaries** for the TrailTime RaceTimer desktop app.

The desktop app's built-in updater checks this repo's **latest Release** and offers a
one-click `Update & Restart`. Each release is tagged `vX.Y.Z` and attaches the
single-file `TrailTime.exe` as its asset.

Source code lives in the private `KoosPiet/RaceTimer` repository. This repo intentionally
contains only releases, not source.

## Publishing a new version
1. In the source repo, bump `<Version>` in `RaceTimer/RaceTimer.csproj`.
2. `dotnet publish RaceTimer/RaceTimer.csproj -c Release -p:DebugType=None -p:DebugSymbols=false`
3. `gh release create vX.Y.Z --repo KoosPiet/RaceTimerUD <path>\TrailTime.exe`
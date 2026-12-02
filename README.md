# The Plant Lab

Previously Crossgrow. Grow plants, discover varieties, restore Prof. Aruna's research garden and visit friends' shared gardens. This repository hosts Android and Linux x86_64 builds and update metadata. Game source stays private.

Version 1.0.2 is an early online test for the owner and invited friends. Independent security review is pending.

[Download Android APK](https://github.com/labsiqbal/crossgrow-releases/releases/latest/download/crossgrow.apk) · [Download Linux x86_64](https://github.com/labsiqbal/crossgrow-releases/releases/latest/download/crossgrow-linux-x86_64.tar.gz)

Version 1.0.2 makes quest targets and rewards easier to read. Each level-up explains new features and seeds, even with Extra tips off. The Stall explains available seeds from the start. The restored v0.11.0 interface, online accounts and current-era garden progress remain compatible.

## Before updating

This major update starts a new garden for saves from before the online era. The app first archives the old save and verifies its backup; migration stops if verification fails. Old progress is not imported into the new garden. Current-era progress is retained.

Install over the existing app and keep its data directory. Uninstalling first can remove both saves and local backups.

## Android

1. Download `crossgrow.apk` from Releases, then open it on Android.
2. If Android asks, allow your browser or file manager to install this app, then confirm installation.
3. Install over your existing Crossgrow app. Its launcher name becomes The Plant Lab.

The app checks for updates automatically. Settings > Check for updates offers a manual check. Downloads open in your browser; Android asks you to confirm installation.

## Linux / Omarchy

1. Download and extract `crossgrow-linux-x86_64.tar.gz`.
2. Close the game, then replace the existing `crossgrow-m0.x86_64` executable. On Omarchy it lives at `~/.local/share/crossgrow/crossgrow-m0.x86_64`.
3. Reopen the game. Keep its separate Godot user-data directory.

Linux checks for updates on launch and at most hourly when you return to the game. Settings > Check for updates offers a manual check. Replacing the executable is manual.

## Accounts and shared gardens

Sign in with email or start as a Guest and link an email account later. Cloud sync carries account progress between devices. Conflicts keep both copies until you choose which to use.

Add friends by LAB code and visit their latest shared garden, including plants, bed upgrades, decorations, gardener appearance and equipped title. Visits are read-only snapshots and show when the garden was updated.

Offline Guest play remains available. Cloud sync and friend visits need a connection. Achievement rewards require server confirmation, including rewards earned offline. Cloud sync accepts saves up to 4 MiB and shared garden views up to 256 KiB. A rejected upload keeps the complete local save and previous cloud copy. Reduce stored items or placed decorations, then try Sync again.

Online features send account, garden and profile data to `theplantlab.minarflow.com`. Friends can see the garden and gardener details you share. Update checks contact GitHub, which receives standard connection data such as IP addresses.

Each release includes `SHA256SUMS`. Android package `dev.crossgrow.m0` and its signing certificate remain compatible with existing installs.

## iOS

There is no iOS build. An APK cannot run on iOS; Apple distribution needs a separate signed build.

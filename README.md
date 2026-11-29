# Crossgrow

A cozy garden game about growing plants, discovering varieties and visiting NPC gardens. This repository hosts public Android and Linux x86_64 builds and update metadata. Game source code is private.

[Download the latest APK](https://github.com/labsiqbal/crossgrow-releases/releases/latest/download/crossgrow.apk)

## Android

1. Download `crossgrow.apk` from Releases, then open it on Android.
2. If Android asks, allow your browser or file manager to install this app, then confirm installation.
3. Install over your existing Crossgrow app. Do not uninstall it first: your garden is saved on the device.

From version 0.9.2, the Android app checks for updates automatically. You can also use Settings > Check for updates. Downloads open in your browser; Android asks you to confirm installation. Updates are optional and offline play still works.

## Linux / Omarchy

[Download the latest Linux x86_64 archive](https://github.com/labsiqbal/crossgrow-releases/releases/latest/download/crossgrow-linux-x86_64.tar.gz)

1. Download and extract `crossgrow-linux-x86_64.tar.gz`.
2. Close Crossgrow, then replace the existing `crossgrow-m0.x86_64` executable. On Omarchy it lives at `~/.local/share/crossgrow/crossgrow-m0.x86_64`.
3. Reopen the game. Keep its separate save directory to preserve your garden.

From version 0.9.3, Linux also checks on launch and at most hourly when you return to the game. Settings > Check for updates offers a manual check. Downloads open in your browser; replacing the executable is manual.

## Current build

This is an early playable prototype with local saves and NPC neighbours. Online accounts, player-to-player visits and cloud saves are not available yet. The app checks GitHub for updates; garden and profile data are not uploaded. GitHub receives standard connection data such as IP addresses.

Each release includes `SHA256SUMS`. The Android package is `dev.crossgrow.m0`; compatible releases retain the same signing certificate.

## iOS

An APK cannot run on iOS. There is no iOS build yet. A future iOS beta requires a separate signed build distributed through Apple, normally TestFlight.

# Zalith Launcher for iOS (unofficial port)

This repository contains two apps:

| Folder | What it is |
| --- | --- |
| `ZalithLauncher/`, `LWJGL/`, … | The original Android app, [Zalith Launcher 2](https://github.com/ZalithLauncher/ZalithLauncher2) (Kotlin / Jetpack Compose). Kept as the reference for features and design. |
| `ios/` | The iOS app. Based on [Amethyst-iOS](https://github.com/AngelAuraMC/Amethyst-iOS) (formerly PojavLauncher iOS), which provides the iOS Java runtime, the OpenGL→Metal layer (MobileGlues) and the game launch code. It is rebranded as "Zalith Launcher"; Zalith's UI and features will be ported over gradually. |

This is an unofficial fork and is not affiliated with the Zalith Launcher or Amethyst teams.
Both upstream projects are GPL-3.0, and so is this one.

## Getting a build

Every push that touches `ios/` runs the **iOS build** workflow (`.github/workflows/ios.yml`) on a GitHub-hosted Mac.
Download the result from the workflow run's **Artifacts** section:

- `ZalithLauncher-ios.ipa`: for sideloading with AltStore / SideStore / Sideloadly.
- `ZalithLauncher-ios-slimmed.ipa`: the same, without the bundled Java runtimes (smaller download).
- `ZalithLauncher-ios-trollstore.tipa`: for TrollStore (can enable JIT by itself).

## Running it

Minecraft Java needs **JIT**, which iOS only allows for sideloaded apps:

- **TrollStore** (supported iOS versions): install the `.tipa`; JIT works out of the box.
- **Sideloaded** (AltStore / SideStore): install the `.ipa`, then enable JIT each launch with StikDebug / SideJITServer or a similar tool.
- The App Store and TestFlight are not possible.

A device with at least 4 GB of RAM is recommended.

## Building locally

Requires macOS with Xcode, JDK 8, CMake, `ldid` and GNU make:

```bash
git clone --recursive <this repo>
cd ios
brew install ldid make
gmake package PLATFORM=2 BOOTJDK=/path/to/jdk8/bin
```

See `ios/README.md` for upstream Amethyst documentation.

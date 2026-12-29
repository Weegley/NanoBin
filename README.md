# NanoBin — Recycle Bin Monitor and Automatic Cleaner for Windows

[![Build status](https://github.com/Weegley/NanoBin/actions/workflows/main.yml/badge.svg)](https://github.com/Weegley/NanoBin/actions/workflows/main.yml)

**[Download for Windows](https://github.com/Weegley/NanoBin/releases/latest)** · **[Website](https://weegley.github.io/NanoBin/)** · **[Русский](README_RU.md)**

Guides: [How to automatically empty the Windows Recycle Bin by size](https://weegley.github.io/NanoBin/automatic-recycle-bin-cleanup/).

NanoBin is a lightweight Windows Forms utility that monitors the Windows Recycle Bin in real time and automatically empties it when its total size exceeds a configurable threshold. It runs in the system tray and supports English and Russian.

![NanoBin Recycle Bin monitor with file count, total size and automatic cleanup settings](https://github.com/user-attachments/assets/e4ae68eb-f625-4fe7-87b1-708765870720)

## Features

- Real-time Recycle Bin file count and total size.
- Automatic cleanup based on a configurable size limit in GB.
- Notifications after automatic cleanup.
- System tray integration with empty/full status icons.
- Tray menu for manual cleanup and exit.
- Automatic English/Russian localization.
- Configuration stored in `App.config`.

## Getting started

1. Download and extract the latest release archive.
2. Start NanoBin and check the current Recycle Bin status.
3. Configure the desired size threshold for automatic cleanup.
4. Keep the application running in the system tray.

**Important:** Automatic cleanup empties the Recycle Bin without confirmation, as documented in the changelog. Restore important files before using automatic cleanup.

## Requirements and build

- Windows
- .NET Framework 4.7
- Visual Studio with .NET desktop development tools for building from source.

Open `NanoBin.sln` and build the solution in Release configuration.

## Documentation and releases

- [Project website](https://weegley.github.io/NanoBin/)
- [Changelog](CHANGELOG.md)
- [GitHub Releases](https://github.com/Weegley/NanoBin/releases)
- [Report an issue](https://github.com/Weegley/NanoBin/issues)

The bilingual website is published from `main:/docs`. Website changes are excluded from the application build workflow.

## License

Free and open source under the [MIT license](LICENSE).

<div align="center">

# Starlit Archive Modloader

**Install mods, switch between saves and keep backups for *Starlit Archive: Idle Collector*, without changing the game's files.**

[![Version](https://img.shields.io/github/v/release/xKittyNyaa/Starlit-Archive-Modloader?label=version&color=c9963f)](https://github.com/xKittyNyaa/Starlit-Archive-Modloader/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/xKittyNyaa/Starlit-Archive-Modloader/total?label=total%20downloads&color=8f7fd0&cacheSeconds=3600)](https://github.com/xKittyNyaa/Starlit-Archive-Modloader/releases)
![Game version](https://img.shields.io/badge/game%20version-1.2.1-3f9c78)

[**Download**](https://github.com/xKittyNyaa/Starlit-Archive-Modloader/releases/latest) · [Installation](#installation) · [Using mods](#using-mods) · [Making a mod](#making-a-mod) · [FAQ](#faq)

<img src="docs/images/mods.png" alt="The Mods page, showing the load order and the details of the selected mod" width="860">

</div>

## Features

| Mods | Saves |
| --- | --- |
| Install from `.zip`, `.7z`, `.rar` or a folder, with drag and drop | Separate save slots for different playthroughs |
| Turn each mod on or off with one click | Automatic backups before, during and after playing |
| Change the load order when mods replace the same file | Manual backups that stay until you delete them |
| Keep a profile for each setup | Import and export saves |
| See conflicts and missing requirements | Progress overview and save health check |

- **Your game files stay untouched.** Mods are added while the game starts. **Play without mods** starts the normal game through Steam.
- **Updates itself.** The modloader tells you when a new release is out and installs it when you click.
- **Built-in log** for finding out why a mod isn't working.

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="docs/images/saves.png" alt="The Saves page, showing save slots and progress"></td>
    <td width="50%"><img src="docs/images/backups.png" alt="The Backups tab, with buttons to restore, rename and export"></td>
  </tr>
  <tr>
    <td align="center"><b>Save slots and progress</b></td>
    <td align="center"><b>Backups</b></td>
  </tr>
</table>

## Requirements

- Windows, 64-bit
- [Starlit Archive: Idle Collector](https://store.steampowered.com/app/4433840/) on Steam
- [.NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/10.0)

## Installation

1. Install the **.NET 10 Desktop Runtime (x64)** if you don't have it.
2. Download the zip from the [latest release](https://github.com/xKittyNyaa/Starlit-Archive-Modloader/releases/latest) and extract it anywhere you like, such as your Desktop.
3. Open **Starlit Archive Modloader.exe**. It finds the game through Steam.

> [!NOTE]
> Windows may show "Windows protected your PC" because the program isn't digitally signed. If you trust the download, choose **More info**, then **Run anyway**.

## Using mods

1. Drop a mod onto the window, or choose **Install mod**.
2. Turn it on.
3. Choose **Play with mods**.

Mods load from top to bottom. If two mods replace the same file, the lower one wins. Changes take effect the next time the game starts.

> [!WARNING]
> Mods can run code inside the game and change your progress. Only install mods you trust.

## Updating

The button at the bottom left shows your version. When a new release is out, it glows and the diamond becomes a **!**. Click it, and the modloader updates and restarts. Your mods, saves and settings stay as they are.

<table>
  <tr>
    <td align="center"><img src="docs/images/version-latest.png" alt="The version button with a rainbow diamond" width="256"></td>
    <td align="center"><img src="docs/images/version-update.png" alt="The version button glowing in rainbow colors with an exclamation mark" width="256"></td>
  </tr>
  <tr>
    <td align="center"><b>Up to date</b></td>
    <td align="center"><b>Update available</b></td>
  </tr>
</table>

Version 1.0.5 and earlier can't update themselves. Download the latest release once to get this feature.

## Making a mod

Choose **⋯** next to **Install mod**, then **Create a new mod**. This makes a starter mod with a guide inside.

<details>
<summary><b>Mod layout and mod.json</b></summary>

```text
My mod/
├── mod.json
├── style.css
├── main.js
└── files/
    └── data/ui/starlit-archive-logo.png
```

Anything in `files` replaces the game file at the same path.

```json
{
  "id": "my-mod",
  "name": "My mod",
  "version": "1.0.0",
  "author": "You",
  "description": "What it does",
  "category": "Interface",
  "gameVersion": "1.2.*",
  "styles": ["style.css"],
  "scripts": ["main.js"],
  "files": "files",
  "dependencies": [],
  "conflicts": []
}
```

</details>

## FAQ

<details>
<summary><b>Where are my mods and backups?</b></summary>

In `Documents\Starlit Archive Modloader`.
</details>

<details>
<summary><b>How do I go back to the normal game?</b></summary>

Choose **Play without mods**, or start the game from Steam. Progress you made with mods stays in your save. To keep it separate, use a different save slot for modded play.
</details>

<details>
<summary><b>A mod stopped working after a game update. What can I do?</b></summary>

Check for a newer version of the mod. If a mod replaces game code from an older game version, the modloader warns you when you press **Play with mods** and can start the game without it. The **Log** page shows what happened during the last modded launch.
</details>

<details>
<summary><b>How do I uninstall it?</b></summary>

Delete the exe. Your mods, save slots and backups stay in `Documents\Starlit Archive Modloader`. Copy out any saves you want before you delete that folder.
</details>

## Help and feedback

Found a bug or have an idea? [Open an issue](https://github.com/xKittyNyaa/Starlit-Archive-Modloader/issues) and include your modloader version, your game version and what the **Log** page shows.

## Disclaimer

This is an unofficial, fan-made tool. It isn't affiliated with or endorsed by Prismaiden. *Starlit Archive: Idle Collector* and its artwork belong to their owners.
# The Duelists of the Roses: Redux III

A free, unofficial fan expansion for *Yu-Gi-Oh! The Duelists of the Roses* (PlayStation 2, USA). This page holds the installers and their updates.

**[Download the newest version](https://github.com/LilArt420/duelists-of-the-roses-redux3-releases/releases/latest)**

## What it adds

- **Four paths of sixteen duelists:** Red, White, the Shadow Realm and the Championship, one castle after another, each duel harder than the last.
- **77 new cards**, the Egyptian Gods among them, new castles and painted story scenes.
- **Duels, map and title menu at 60 fps** at the game's normal speed, and a 16:9 widescreen picture.
- **Eight saves** on one memory card.
- **Resume:** the game continues where you closed it.

Only in the Mac version for now:

- **Mouse play:** the game's glove follows the pointer.
- **Card Store:** booster packs, bought with the points you win in duels.
- **Online Duel:** a duel against another player, with a shared code. The loser loses a card. The code contains the host's internet address: give it only to someone you trust.
- **Settings window**, the winter, violet and black map colours, and the tabs of the map's rose panel.

On Windows and Linux the title menu still shows Card Store and Settings, but choosing them does nothing. Duel World opens Custom Duel.

## What you need

**No game disc and no BIOS are included, and please don't ask for them here.** You need your own:

- a disc image (.iso) of the game, USA release, version 1.00
- the BIOS file of your own PlayStation 2

| | |
|---|---|
| **Mac** | Apple chip, macOS 12 or later, Rosetta |
| **Windows** | Windows 10 (version 1903 or later) or 11, 64-bit, Direct3D 11 graphics, Microsoft Visual C++ Redistributable (x64) |
| **Linux** | 64-bit desktop with an Intel or AMD processor: Ubuntu 22.04, Debian 12, Fedora 36, SteamOS 3.5 or later, and Python 3 |

**The Windows and Linux versions are new and have not been played on a real PC yet.** Please open an issue and tell us how it went, also when it works.

## Installing

1. Download the installer for your system from the [Releases page](https://github.com/LilArt420/duelists-of-the-roses-redux3-releases/releases/latest) and unpack it.
2. Open it, then choose your disc image and your BIOS file.
3. Press Install. Your disc image is only read, never changed.

The installers are not signed by Apple or Microsoft, so your system warns you the first time. Only use installers from this page.

- **Mac:** open the installer once and close the warning. Then open System Settings, Privacy & Security, scroll down and choose Open Anyway.
- **Windows:** in the blue window choose More info, then Run anyway.
- **Linux:** start `Install Redux III.sh`. If a double click does nothing, open a terminal in that folder and run `sh "Install Redux III.sh"`.

## Updates

Once a day, when the game starts, and whenever you open the installer, it asks this page whether there is a newer version. Nothing is installed before you agree. To stop the daily question, write `updates = off` in options.txt.

You can also run a newer installer yourself: it finds the disc and BIOS of your current install, and your saves and settings stay.

## Problems

Open an issue and say which system you use, which version, and what you did just before it happened. Please don't attach the disc image, the BIOS or anything made from them.

## Credits

Redux III stands on years of work by the people who modded this game before us. Thank you!

- **[Redux II](https://github.com/batzpup/Redux-II-Patch)**, the mod Redux III is built on: [Clovis](https://www.youtube.com/@ClovissenpaiDotR), patch published by [batzpup](https://github.com/batzpup)
- **[All Cards Mod](https://www.youtube.com/watch?v=uPyH5HiRlwg)**, whose changes are part of Redux II: Clovis
- **[DotR Redux](https://archive.org/details/dotr-redux)**, the original: design by Clovis and [hippochan](https://github.com/rjoken), modding tools by hippochan and [Blayr](https://github.com/Blayr), special thanks to [GenericMadScientist](https://github.com/GenericMadScientist)
- **Tools and research for modding the game:** [batzpup](https://github.com/batzpup/DotrModdingToolRedux) and [Blayr](https://github.com/Blayr/DOTR-Modding-Tool) (modding tools), [hippochan](https://github.com/rjoken/DOTRMap) (map editor), [LordMewtwo73](https://github.com/LordMewtwo73/YGO-DOTR-Text-Editor) (text editor), [GenericMadScientist](https://github.com/GenericMadScientist/DotR-Documentation) (how the game works inside)

Redux III is a changed version of Redux II 1.0.2, which is published under the GNU General Public License, version 3.  
The game runs on [PCSX2](https://pcsx2.net), free software under the GNU General Public License, version 3 ([source of the version used](https://github.com/PCSX2/pcsx2/tree/v2.7.148)).

## Licence and source

The changes Redux III makes to the game are free software under the [GNU General Public License, version 3](LICENSE), like Redux II. Their source is in `redux3-source-<version>.zip`, beside the installers of every release. The licence does not cover the pictures and names of Yu-Gi-Oh! characters and cards.

Yu-Gi-Oh! and The Duelists of the Roses belong to their owners. This project is not affiliated with or endorsed by them. It is free of charge. The programs inside keep their own licences (see ABOUT.txt in the package).

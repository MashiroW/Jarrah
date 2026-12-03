<div align="center">
<img src="docs/logo.png" alt="Jarrah" width="70%">
<p>Consider starring the project !</p>
<br><br>

[![Version](https://img.shields.io/badge/version-1.3.2-2ea44f?style=for-the-badge)](https://github.com/MashiroW/Jarrah/releases/latest) [![Windows](https://img.shields.io/badge/Windows-0078D6?style=for-the-badge)](#what-you-need) [![GPU: NVIDIA 4 GB+](https://img.shields.io/badge/GPU-NVIDIA%204%20GB%2B-76B900?style=for-the-badge&logo=nvidia&logoColor=white)](#what-you-need) [![Needs Silver 2017](https://img.shields.io/badge/needs-Silver%20(2017)-b8860b?style=for-the-badge)](#what-you-need) [![Discord](https://img.shields.io/badge/Discord-join-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/HXs2p2m7Z5)

</div>

---

**Jarrah** is a mod for *Silver*, the 1999 action RPG, built on the 2017 release you already own. It adds what the
game never had: HD pictures, 60 frames a second, co-op, new game modes (some of them were lost from the 1999 version).
Every enhancement can be switched on or off, and the game as it was is always one key away.

### Jarrah aims at one complete experience of *Silver*, with everything at once.

*If you would rather play the original 1999 game exactly as it was, in the best conditions on a modern PC, have a look
at [Verdante](https://github.com/MashiroW/Verdante), a ready-to-play Windows 98 SE virtual machine (86Box).*

> [!WARNING]
> **Jarrah is still experimental.** It is a young project and you may run into bugs. If something goes wrong,
> please [**open an issue**](https://github.com/MashiroW/Jarrah/issues/new): every report helps make Jarrah better for
> everyone. See [Report a bug](#report-a-bug) for what to put in it.

<div align="center">
<a href="https://github.com/MashiroW/Jarrah/raw/main/docs/trailer.mp4"><img src="docs/trailer_thumb.jpg" alt="Watch the Jarrah trailer" width="100%"></a>
</div>

## What it adds

| | |
|---|---|
| 🖼️ **HD assets** | The rooms and their animations, the characters, the interface, the fonts and the cutscenes, up to four times sharper. Made on your PC from your own copy of the game. |
| ⚡ **60 frames a second** | Smooth motion, all through the game. |
| 🎮 **Local co-op** | Up to three players on one screen, with Xbox controllers. |
| 🌐 **Network co-op** | Host a game or join one on your local network. |
| ⚔️ **New game modes** | New ways to play the adventure. |
| 🛠️ **Fixes and comforts** | Many small things that make the game nicer to play today. |
| 🕰️ **1999, 2017 or Jarrah** | Press **G** at any time to switch between Jarrah, the look and pace of the 1999 game, and the 2017 release as it is. |

## What you need

- **Your own copy of *Silver***, the 2017 version, from Steam or GOG. Jarrah does not contain the game.
- **Windows** (the project has not been tested on Linux yet).
- For the HD assets only (optional): an **NVIDIA graphics card** (4 GB or more), **during the installation only**,
  free disk space, and an Internet connection the first time.

Your saved games are never touched.

## Install

1. Download the [latest release](https://github.com/MashiroW/Jarrah/releases/latest) and unzip it anywhere.
2. Run **`Jarrah Setup.exe`** (keep it beside its `files` folder).
3. Tell it whether your copy is from Steam or GOG, and install.
4. Choose your HD assets, or skip them and come back later.

Then play the game from Steam or GOG, as always.

<div align="center">
<img src="docs/setup_hd.png" alt="Jarrah's Setup on the HD assets page: Light HD or Ideal HD, with or without the cutscenes" width="100%">
</div>

## The HD assets

The HD assets are made on your PC, from your own copy of the game, by
[**Prisma**](https://github.com/MashiroW/Prisma), a separate tool that the Setup installs for you. Two versions are
offered, and you make one at a time:

| | Light HD | Ideal HD |
|---|---|---|
| **Result** | A clear step up from the original | The finest: visible at 1080p, striking at 1440p and 4K |
| **Time to make** | A few hours | Several days |
| **Graphics card** (installation only) | NVIDIA, 4 GB or more | NVIDIA, 8 GB or more |
| **Disk space** | About 22 GB | About 22 GB |
| **With the cutscenes** | +57 GB, about 4 hours more | +57 GB, about a day more |

You can stop at any time: what is made is kept, and running the Setup again goes on from there. The Setup shows
exactly how much time and space your choice needs before it starts.

<img src="https://github.com/user-attachments/assets/6ce40197-499e-4e14-ab35-ef5ad8a4fc63" alt="Two rooms of the game, first in the original 4:3 picture, then widened to 16:9" width="100%">

## Playing

Everything is in the game's own menus:

- **Play**: Single Player, or Online Co-op.
- **Options → Advanced Options**: every enhancement, by category, on or off.

**Local co-op:** players 2 and 3 press **Start** on an Xbox controller.

| | |
|---|---|
| **Left stick** | Move |
| **A** | Use |
| **RT** (held) | Fight: **A** strikes or shoots, the stick gives the blows, **B** shields or dodges |
| **LB / RB** | Change target |
| **B** | Ring menu |
| **X / Y** | Globe level / shots |
| **D-pad** | Switch character |

## Updates and uninstall

When a newer Jarrah comes out, the game's main menu shows **Update available** in its bottom-left corner (one
click installs it), and the Setup offers it too. Nothing is ever updated without asking, and everything works
offline.

To remove Jarrah, run **`Uninstall Jarrah.exe`** or use Windows' Apps list. You choose whether the HD assets go
too. Your game and your saved games stay as they are.

## Report a bug

Jarrah is still experimental, so bug reports are very welcome. Please report them in the
[**Issues**](https://github.com/MashiroW/Jarrah/issues) tab, one issue per problem, with:

- what happened, and what you expected instead;
- how to make it happen again, step by step (where in the game, what you did);
- your Jarrah version (shown at the bottom left of the main menu) and whether your copy is from Steam or GOG;
- the log file **`jarrah_mod.log`**, found in `%LOCALAPPDATA%\Jarrah` (paste that path in the Windows Explorer
  address bar), and a screenshot if it shows the problem.

Before opening a new one, have a quick look at the existing issues: yours may already be there.

## Coming next: a 16:9 mode

A **widescreen 16:9 mode** is in the works: the rooms widened to fill today's screens, instead of the 4:3 picture
with black bars on its sides.

<div align="center">
<img src="docs/widescreen.gif" alt="Two rooms of the game, first in the original 4:3 picture, then widened to 16:9" width="100%">
<br><sub>Work in progress: two rooms widened from 4:3 to 16:9.</sub>
</div>

If you want to see it arrive, the best way to help is to **give this repository a star** ⭐ (the button at the top
right of this page). Every star gives the project a little more visibility and a lot more motivation to finish it.
Thank you for your support!

## Why is it not open source?

I would have liked Jarrah to be open source. Following negotiations with THQ Nordic that did not go the way I had hoped, I have decided not to publish its source code for now. I did my best for things to turn out differently, and I am truly sorry about this situation.

**To be clear: Jarrah contains no code and no files from the game, and its code is entirely my own work.** To play, you need your own copy of Silver.

## Community

Questions, feedback, or just want to follow the project? Join the [Discord](https://discord.gg/HXs2p2m7Z5).

---

<sub>Jarrah is an unofficial fan project by Mash, not affiliated with THQ Nordic. It contains nothing from the
game: you need your own copy to play.</sub>

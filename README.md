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

Want the details? See [every option, in detail](#every-option-in-detail).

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

## Every option, in detail

All of these are in **Options → Advanced Options**, sorted by the same categories. Click a category to open it.

<details>
<summary><b>🔧 Fixes</b> <sub>· 4 options · bugs of the game, fixed</sub></summary>
<br>

| Option | <sub>What it does</sub> |
|---|---|
| **Party Screen Fix** | <sub>Fixes an original bug: after a conversation, the party screen's buttons stopped working.</sub> |
| **Live Music Volume** | <sub>The music volume slider changes the music playing at once, not only the next one.</sub> |
| **No Lost Clicks** | <sub>A very quick click, pressed and released between two frames, is never lost.</sub> |
| **Back Button Sound** | <sub>The Back button of the in-game menu plays its sound, like every other Back button.</sub> |

</details>

<details>
<summary><b>🛠️ Quality of life</b> <sub>· 9 options · smoother controls, a smarter party, a more responsive game</sub></summary>
<br>

| Option | <sub>What it does</sub> |
|---|---|
| **No Ally Click** | <sub>A left click on an ally no longer selects it (it often happens by accident in fights). The portraits, number keys and selection box still do.</sub> |
| **Dynamic Camera** | <sub>The camera glides to keep your character in the middle, and frames you and nearby enemies together. Your own scrolling always comes first.</sub> |
| **Camera Pan Speed** | <sub>How fast the view scrolls at the screen's edges, with the scroll keys and with the middle button, from 50 % to 300 % (100 % is the game's own).</sub> |
| **Middle Button Pan** | <sub>Hold the middle mouse button and move the mouse to drag the view.</sub> |
| **AI Line of Fire** | <sub>Companions cast their globe only when the bolt can reach its target, otherwise they first walk to a clear shot. No more magic wasted against a wall.</sub> |
| **Instant Pointer** | <sub>The pointer moves at once with the mouse, without waiting for the next frame.</sub> |
| **Low Latency** | <sub>No frames queued by the graphics driver: you always see the latest frame, for less input lag.</sub> |
| **Steam Playtime** | <sub>Steam shows you playing Silver while Jarrah runs, and counts your hours.</sub> |
| **Start in a Window** | <sub>The game starts in a 1280 × 960 window instead of full screen.</sub> |

</details>

<details>
<summary><b>🎮 Co-op</b> <sub>· 3 options · up to three players, on one screen or over your network</sub></summary>
<br>

| Option | <sub>What it does</sub> |
|---|---|
| **Local Co-op** | <sub>Players 2 and 3 join by pressing Start on an Xbox controller, and play on the same screen (see the controls above).</sub> |
| **Player 1 Controller** | <sub>Player 1 plays with the first controller too, with the same controls as players 2 and 3. The keyboard and mouse still work.</sub> |
| **Online Co-op** | <sub>Play → Online Co-op: host a game or join one on your local network. A guest plays as player 2 or 3 with their own view, on a controller or the keyboard.</sub> |

</details>

<details>
<summary><b>🖼️ Visuals</b> <sub>· 9 options · HD assets, lighting, framing</sub></summary>
<br>

| Option | <sub>What it does</sub> |
|---|---|
| **HD Backgrounds** | <sub>The rooms and their animations in HD.</sub> |
| **HD Sprites** | <sub>The interface, portraits, items, pointer and effects in HD.</sub> |
| **HD Fonts** | <sub>With HD Sprites: the letters in HD too.</sub> |
| **HD Characters** | <sub>Characters, monsters and objects drawn at four times the resolution.</sub> |
| **HD Cutscenes** | <sub>The story's cutscenes, the movies between the scenes, in HD.</sub> |
| **Dynamic Light** | <sub>Glowing magic (fire orbs, ice bolts, sparks, healing) lights the room around it, with or without the HD options.</sub> |
| **Pixel Perfect Zoom** | <sub>Pixel Perfect follows the Zoom slider: from the original size up to the whole screen height.</sub> |
| **Black Bars** | <sub>Plain black bars around the picture instead of the blurred background.</sub> |
| **Compare Key (G)** | <sub>The G key switches between Jarrah, the 1999 game's look and the 2017 release.</sub> |

<sub>The HD options need the HD assets, made by the Setup. Until they are made, these options stay greyed out.</sub>

</details>

<details>
<summary><b>🕰️ The 1999 game</b> <sub>· 8 options · what the 2017 release changed or lost, brought back</sub></summary>
<br>

| Option | <sub>What it does</sub> |
|---|---|
| **60 Frames a Second** | <sub>60 frames a second, as in 1999 (the 2017 release draws 30). The game's speed does not change.</sub> |
| **1999 Game Speed** | <sub>The 1999 game's speed: 70 ticks a second (the 2017 release runs 14 % slower).</sub> |
| **1999 Invisibility** | <sub>Invisible things (hidden chests, the invisibility ring) seen through a ripple, as in 1999.</sub> |
| **1999 Animations** | <sub>Room animations at their 1999 speed, each at its own rate (the 2017 release plays them all at 15 a second).</sub> |
| **1999 Hand Pointer** | <sub>The pointer turns into a hand over the rooms' mechanisms (levers, the Gno telescope), as in 1999.</sub> |
| **1999 Saved Music** | <sub>A saved game keeps its music, as in 1999 (the 2017 release plays the opening track again).</sub> |
| **1999 Title Music** | <sub>The main menu's music as in 1999: one phrase every 8 seconds, never over each other.</sub> |
| **Infogrames Logo** | <sub>The 1999 game's Infogrames logo before the intro.</sub> |

</details>

<details>
<summary><b>⚔️ Game modes</b> <sub>· 3 modes · Play → Game Modes</sub></summary>
<br>

| Mode | <sub>What it is</sub> |
|---|---|
| **Boss Rush** | <sub>The story's bosses one after the other, with the party and gear you would have at that point. Your best time is kept.</sub> |
| **Survival** | <sub>Hold a place against endless, ever stronger waves, with loot to match. A boss every five waves.</sub> |
| **Duel** | <sub>Player against player, both as David. Choose the place, player 2's colour and what both carry.</sub> |

</details>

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

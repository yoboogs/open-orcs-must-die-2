# Open Orcs Must Die 2!

**Open Orcs Must Die 2!** is an unofficial, fan-made rewrite of the engine of **Orcs Must Die! 2**, written from scratch in Rust. It is a playtest build: a work in progress, released so people can try it.

**This repository contains no game files.** The program reads the game's levels, models, textures, sounds and text at run time from **your own Steam install of Orcs Must Die! 2**, the way OpenMW works with Morrowind. Without the original game installed, it does nothing.

Open Orcs Must Die 2! is not affiliated with, endorsed by, or connected to Robot Entertainment. Orcs Must Die! is a trademark of its owner, named here only to say which game this works with. Buy the game on Steam to use this.

![Orcs walking into spike and brimstone traps on Caldera](media/gif-traps.gif)

| | |
|---|---|
| ![Traps on Caldera](media/01-traps-caldera.png) | ![Traps and the blunderbuss on The Edge](media/02-traps-the-edge.png) |
| Caldera: orcs walk onto spike and brimstone traps | The Edge: the War Mage holds the cliff path |
| ![The Sorceress fighting on Caldera](media/03-fight-caldera.png) | ![A rolling log on Passages](media/04-rolling-log-passages.png) |
| Caldera: the Sorceress and her bladestaff | Passages: the level's rolling log ploughs through a group of orcs |
| ![The spellbook](media/05-spellbook.png) | ![The victory screen](media/06-win-page.png) |
| The spellbook | The victory screen with skulls and an awarded trap |
| ![The level select](media/07-level-select.png) | ![The Mods page](media/08-mods-page.png) |
| The campaign level select | The Mods page, with an example mod turned on |

| | |
|---|---|
| ![Bladestaff fight](media/gif-fight.gif) | ![Rolling log](media/gif-log.gif) |

All pictures are of Open Orcs Must Die 2! running. The art in them is the original game's, read from a Steam install; none of it is in this repository's download.

## What works

- The story campaign's levels, with waves, traps, weapons, gear and the original's level hazards (carts, chandeliers, rolling logs and the rest)
- A profile with skulls, the spellbook, unlocks and upgrades (its own save file; the original's save is never opened)
- Co-op between two PCs (tested with 2 players on a home network)
- Menus, the HUD and end screens drawn from the game's own pictures
- **Mods**: textures, sounds, models, effects, traps, weapons, mobs, waves, campaigns and text can all be changed or added, far beyond what the original's Workshop allowed. Mods made with the original game's Workshop Tool load too. See [MODDING.md](MODDING.md)

Many numbers are still stand-ins, and parity with the original is not proven. Expect rough edges and bugs.

## What you need

- Windows 10 or 11, 64-bit
- Orcs Must Die! 2 installed through Steam (the DLC packs are optional)
- A graphics card with DirectX 12 or Vulkan

## How to run it

1. Download `open-omd2-build40-windows-x64.zip` from the [Releases](../../releases) page.
2. Unzip it anywhere (not inside the game's folder).
3. Double-click `play.cmd`.
4. Windows SmartScreen may say the program is not recognised (it is not signed). Click **More info**, then **Run anyway**.
5. It finds the game through Steam. If it can't, a screen with a **Browse** button appears: point it at the `Orcs Must Die 2` folder in your Steam library.

The keys are the original game's defaults; change them under Options, Key Bindings. The program's own save file and settings live in `%APPDATA%\omd2\`. To remove it, delete the unzipped folder and that folder.

It never writes to the game's install and never changes the original game's save.

## Mods

Open Orcs Must Die 2! is moddable. Put a mod folder in `%APPDATA%\omd2\mods\`, then turn it on in Options, More, Mods and restart. A mod can replace any texture (PNG works), sound (WAV works), model, animation or effect, change or add traps, weapons, mobs, heroes and upgrades with the original's definition XML, change waves, add campaigns and change the game's text. Mods made with the original game's Workshop Tool work too (a downloaded Workshop zip is unpacked into its own folder first). [MODDING.md](MODDING.md) has the folder layout and what each kind of file does.

## Co-op (2 players)

Both players must use the **same build** (build 40). Other builds refuse to join.

1. The host double-clicks `host.cmd`. The lobby shows an address and a token. The first time, Windows Firewall asks: allow it.
2. The other player double-clicks `join.cmd` and types in the address and the token.
3. The host presses START.

`host.cmd` starts on Caldera. To host another level, open `host.cmd` in Notepad and change `Caldera` to that level's name.

Over the internet, the host must forward **UDP port 40640** on their router to their PC and give the other player their public address, or both players use a virtual LAN tool. Only play on a home network has been tested.

## Checking the download

```
SHA256 (open-omd2-build40-windows-x64.zip) = 190172304300501e8647f74dc1d8e6f639c670ee13e8e1abd954ef5d7a08396c
SHA256 (omd2-client.exe)                  = f662737248ab801eb2b985e17ae71eee21e7d932421a74eb47cadd5ee3569fa4
```

In PowerShell: `Get-FileHash open-omd2-build40-windows-x64.zip`

## Reporting problems

Open an issue with what you did, what you saw, and what you expected. A screenshot helps.

## Licences

The program is built with many open-source Rust crates (Bevy, wgpu and others); their licences and notices are in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt), also included in the download. The original game's content is not covered by anything here and belongs to its owner.

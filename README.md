# omd2-rewrite

An unofficial, fan-made rewrite of the engine of **Orcs Must Die! 2**, written from scratch in Rust. It is a playtest build: a work in progress, released so people can try it.

**This repository contains no game files.** The program reads the game's levels, models, textures, sounds and text at run time from **your own Steam install of Orcs Must Die! 2**, the way OpenMW works with Morrowind. Without the original game installed, it does nothing.

This project is not affiliated with, endorsed by, or connected to Robot Entertainment. Orcs Must Die! is a trademark of its owner, named here only to say which game this works with. Buy the game on Steam to use this.

## What works

- The story campaign's levels, with waves, traps, weapons, gear and the original's level hazards (carts, chandeliers, rolling logs and the rest)
- A profile with skulls, the spellbook, unlocks and upgrades (its own save file; the original's save is never opened)
- Co-op between two PCs (tested with 2 players on a home network)
- Menus, the HUD and end screens drawn from the game's own pictures

Many numbers are still stand-ins, and parity with the original is not proven. Expect rough edges and bugs.

## What you need

- Windows 10 or 11, 64-bit
- Orcs Must Die! 2 installed through Steam (the DLC packs are optional)
- A graphics card with DirectX 12 or Vulkan

## How to run it

1. Download `omd2-rewrite-build40-windows-x64.zip` from the [Releases](../../releases) page.
2. Unzip it anywhere (not inside the game's folder).
3. Double-click `play.cmd`.
4. Windows SmartScreen may say the program is not recognised (it is not signed). Click **More info**, then **Run anyway**.
5. It finds the game through Steam. If it can't, a screen with a **Browse** button appears: point it at the `Orcs Must Die 2` folder in your Steam library.

The keys are the original game's defaults; change them under Options, Key Bindings. The program's own save file and settings live in `%APPDATA%\omd2\`. To remove it, delete the unzipped folder and that folder.

It never writes to the game's install and never changes the original game's save.

## Co-op (2 players)

Both players must use the **same build** (build 40). Other builds refuse to join.

1. The host double-clicks `host.cmd`. The lobby shows an address and a token. The first time, Windows Firewall asks: allow it.
2. The other player double-clicks `join.cmd` and types in the address and the token.
3. The host presses START.

`host.cmd` starts on Caldera. To host another level, open `host.cmd` in Notepad and change `Caldera` to that level's name.

Over the internet, the host must forward **UDP port 40640** on their router to their PC and give the other player their public address, or both players use a virtual LAN tool. Only play on a home network has been tested.

## Checking the download

```
SHA256 (omd2-rewrite-build40-windows-x64.zip) = 834ce5c28da305a8c42314dacb0f917c79e469c1215432ea775747d95303f065
SHA256 (omd2-client.exe)                      = f662737248ab801eb2b985e17ae71eee21e7d932421a74eb47cadd5ee3569fa4
```

In PowerShell: `Get-FileHash omd2-rewrite-build40-windows-x64.zip`

## Reporting problems

Open an issue with what you did, what you saw, and what you expected. A screenshot helps.

## Licences

The program is built with many open-source Rust crates (Bevy, wgpu and others); their licences and notices are in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt), also included in the download. The original game's content is not covered by anything here and belongs to its owner.

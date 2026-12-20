# Modding Open Orcs Must Die 2!

Open Orcs Must Die 2! loads mods, and it lets them change much more than the original game's Workshop mods could. This page is the short version for players and mod makers.

A mod holds only its maker's own work. Never put the game's own files into a mod or share them.

## Where mods go

Each mod is a folder in the mods folder:

```
%APPDATA%\omd2\mods\
  MyTrapMod\
    mod\
      art\Act2\floors\MainFloor1_df.png       <- a texture (PNG or DDS)
      sound\FX\Blunderbuss_Fire_1_v3.wav       <- one sound
      game\ensembles\mytrap.xml                <- traps, weapons, mobs, heroes, upgrades
      game\onslaughts\CalderaSpawn1.onslaught  <- a wave list
      game\campaigns\mylevels.xml              <- campaigns and level records
      Localization\default\StringTable.xml     <- text by string id
    modinfo.txt                                <- optional: name, version, author
```

Everything under `mod\` sits at the same path the file has in the game's own data. Case and slash direction don't matter. Make the `mods` folder if it isn't there.

This is the same layout as the original game's Workshop mods, so a mod made with the original's Workshop Tool can be copied in as it is. A downloaded Workshop zip is unpacked into its own folder so that `mods\<Name>\mod\...` exists.

## Turning mods on

Mods are off until you turn them on:

1. Start the game, open **Options**, then **More**, then **Mods**.
2. Turn a mod **On** and press **Accept**.
3. Start the game again. While mods are loaded, **Mods Enabled** shows in the top-left corner.

The Mods page writes `%APPDATA%\omd2\mods.txt`, the load order: one folder name per line, first to last, a line starting with `-` is off. When two mods change the same file, the later one wins. You can also start the game with `play.cmd --mods` to turn mods on for one run.

## What a mod can change

| | Original game's Workshop | Open Orcs Must Die 2! |
|---|---|---|
| Textures | DDS only | any texture; a PNG can stand in for a DDS |
| Sounds and music | no | replace any sound by sample or by event, add new sound events from a WAV |
| Models, animations, effects, menu pictures | no | replace by path |
| Traps, weapons, mobs, heroes, upgrades (definition XML) | yes | yes, same files and rules |
| Wave lists and timings | yes | yes |
| Add a trap to a hero's spellbook without restating the hero | no | yes (`AddToCharacter`) |
| New campaigns and level lists | no | yes (`game\campaigns\*.xml`) |
| Game text by string id | no | yes |
| Loot tables | no | yes |
| New levels (new maps), scripting | no | not yet |

Some details:

- **Definitions.** `game\ensembles\*.xml` uses the original's ensemble XML. A definition with the same name as one of the game's replaces it whole: to change one number of a trap, copy the trap's whole definition and change that number. A new name adds a new item.
- **Adding to the spellbook.** Without restating the whole hero, so two trap mods can be used together:

  ```xml
  <AddToCharacter name="PlayerWarmage">
    <Gear><Name>MyTrapGear</Name><UnlockType Cost="5">Purchase</UnlockType></Gear>
  </AddToCharacter>
  ```

  A mod's items are marked `MOD:` with the mod's name in the spellbook.
- **Sounds.** A WAV named after a sample (`sound\<Bank>\<sample>.wav`) or after a sound event (`sound\events\<event path>.wav`) replaces it. Numbered files in a folder (`1.wav`, `2.wav`, ...) are played as random variations.
- **modinfo.txt** (optional), one `key = value` per line: `name`, `version`, `author`, and `packs` for the DLC packs the mod needs. A mod that needs a pack you don't have says so on the Mods page and doesn't load.

## Co-op with mods

Both players need the same mods, in the same order. The host refuses a player whose mods differ and names the mods that don't match.

## Your purchases

If you turn a mod off, the things you bought from it stay in your profile, hidden, and come back when the mod is on again.

## Not built yet

New levels (new maps), a level editor, scripting of new effects or AI, importing models from common formats, new menu screens, a new playable hero, and reloading a mod without restarting the game.

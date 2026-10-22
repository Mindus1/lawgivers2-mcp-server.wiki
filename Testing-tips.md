## Saves

Ending a turn makes the game save the world. So does "Save and exit". If you don't want a test in your save, back up the saves first and copy them back afterwards, with the game closed:

```
%USERPROFILE%\AppData\LocalLow\SomniumSoft\Lawgivers II\Worlds
```

Killing the game instead of quitting it throws away everything since the last save, which is a quick way to undo a test.

## Settings of other mods

Switching a mod off and on in the Mods window really switches it, and mods store their settings. The Cheat Menu, for one, switches its cheats off when it's switched off, and that's saved in its config. Put such settings back after testing.

## Building while the game runs

A mod's build usually copies the DLL into `BepInEx\plugins`, which fails while the game has it loaded. Close the game, build, start it again, and use `load_save` to get back into the game.

## The map

Clicks where there's no UI go to the map. The map has no hover. Right after loading, the camera flies to your country; clicks before it stops land somewhere else. `load_save` waits for it, so this only matters after loading a save some other way.

## Tooltips

The game's tooltips follow the real mouse, not the server's pointer, so they don't show up in screenshots after `ui_hover`. The server reads them directly instead: they appear as labels, and as `tooltip:` hints on disabled elements, which often say why something can't be used right now.

## Errors

After building a mod, check `game_log` with `errors_only`. When a Mod Library event handler fails, the error names the class it came from.

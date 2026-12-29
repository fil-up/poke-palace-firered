# Keeping your save across game updates (RetroArch on a phone)

Short version: your **in-game save** (START > SAVE) carries into every new
build. RetroArch **save states** do not. Save in the game before you update,
keep the ROM's file name the same, and pick CONTINUE.

The game side of this (what is protected and how it is tested) is in
`pokefirered/SAVE_COMPAT.md`.

## The two kinds of save

| | In-game save | RetroArch save state |
|---|---|---|
| How | START > SAVE | Quick Menu > Save State |
| File | `<rom name>.srm` | `<rom name>.state`, `.state1`, ... |
| Survives a game update | Yes, tested before each build | No, tied to one exact build |
| Use it for | Your real progress | A quick rewind inside one sitting |

## One-time setup in RetroArch

1. **Use the mGBA core.** It is the one the saves are tested on.
2. **Keep one file name for the ROM**, for example `PokePalaceRed.gba`, forever.
   RetroArch names the save after the ROM: `PokePalaceRed.gba` uses
   `PokePalaceRed.srm`. A new build with a different file name starts with no save.
   If you already saved under an older file name (the first build was called
   `pokefirered.gba`), rename that save to match: `pokefirered.srm` becomes
   `PokePalaceRed.srm`, in the same save folder. Then delete the old ROM.
3. **Settings > Saving > SaveRAM Autosave Interval: 10 seconds.** By default
   RetroArch only writes the save file when you close the game, and phones
   kill apps in the background. With this on, an in-game save reaches the file
   within seconds.
4. **Settings > Saving > Don't Overwrite SaveRAM on Loading Save State: ON.**
   Without it, loading an older state also rolls your in-game save back to
   that moment.
5. **Find your save folder once:** Settings > Directory > Save Files shows it.
   - iPhone: Files app > On My iPhone > RetroArch > RetroArch > saves
   - Android: internal storage > RetroArch > saves
   - If "Sort Saves into Folders by Core Name" is on, look in the `mGBA`
     folder inside it.

## Every time there is a new build

1. In the game you have now: **START > SAVE**. If you were living on a save
   state, load it first, then do the in-game save.
2. **Quick Menu > Close Content**, so the save file is fully written.
3. **Back up the save:** copy `PokePalaceRed.srm` somewhere safe (Files, iCloud,
   Drive) with the date in the name. Ten seconds, and it makes every update
   undoable.
4. **Replace the ROM** with the new one, same file name, same folder.
5. Start the game and pick **CONTINUE**. Do not load a save state from the
   old build.
6. Make new save states from here on. The old ones can be deleted.

What you may notice after an update:

- **You start outside the last Pokemon Center you used** instead of where you
  saved. That happens only when the map you saved on was changed, so you can
  never load into a wall. Party, bag, badges, lessons and GRADES are untouched.
- The "Previously on your quest" recap is skipped that one time.

## Putting a save file in by hand

Close the game, copy the file into the save folder, and give it the ROM's
name with `.srm` on the end (`PokePalaceRed.srm`). A `.sav` from another GBA
emulator is the same format: rename it to `.srm`.

## If something looks wrong

Stop, do not save over it, and close the game. Copy your dated backup back
into the save folder under the ROM's name, and send the broken `.srm` to the
project: it can be read and replayed on the new build to find what happened
(`tools/quiz/save_compat/savefile.py info`, `test_upgrade.py`).

## Not checked on a real phone yet

The game side is tested headless on the mGBA core. The RetroArch menu names
come from the RetroArch docs; the folder paths are the documented defaults and
your install can differ, which is why step 5 of the setup says to look.

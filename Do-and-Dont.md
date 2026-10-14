# Do and Don't

A quick list of what is safe, what is risky, and what will break the game.

## ✅ Do

* **Make a backup copy of the game folder** before you start modding seriously. The toolkit has its own
  rollback, but a full copy protects against everything else.
* **Close the game** before installing or restoring mods.
* **Start from `mods\_template\`** (copy and rename it). Ideally put only the files you changed into it. Copying
  whole decompile folders is fine too, because files identical to the game are skipped automatically.
* **Keep the original file names** exactly as **Unpack and decompile** writes them.
* **Keep the number of lines** in `TEXTxxxx.txt` files, and keep the codes `#s1`, `#*1`, … in the strings.
* **Keep texture proportions** (a 1024×512 texture can become 2048×1024, but not 1024×1024).
* **Save edited textures as PNG or TGA.** The toolkit compresses them back into the original format with the
  original number of mip-maps.
* **Test one change at a time**: one car, one sound, one text. Then combine.
* **Use "Restore original"** before you uninstall or update the game, and before you install other tools that
  modify `Data\`.
* **Install the community patch V2** for the best experience. It is compatible with all mods.
* **Support the original authors**: [Beat That! Revival](https://hot-wheels-beat-that-revival.com/) and
  [Technyx](https://github.com/PredatorCZ/Technyx).

## ❌ Don't

* **Don't edit `ARCHIVE0.AR` or `CDFILES.DAT` by hand** or with other tools while toolkit mods are installed.
  Restore first.
* **Don't delete `CDFILES.DAT.hwbt_backup` / `hwbt_backup.txt`** while mods are installed: they are the only way
  back to the original.
* **Don't copy the game folder over itself, or "repair" it, while mods are installed.** Restore first.
* **Don't make font atlases bigger than 1.5× the original**: a 2× atlas crashes the game (1.5× works).
* **Don't make textures bigger than 16 MB** (for example DXT3 8192×4096 or uncompressed 4096×2048). The bank format
  can't hold them, and the toolkit refuses.
* **Don't upscale every texture to 4K.** The game is a 32-bit program limited to 2 GB of memory.
* **Don't use Cyrillic or other non-Western characters in texts.** The game's text tables are Windows-1252 and its
  fonts have no such letters. The toolkit stops with an error.
* **Don't rename sound or phrase files** unless you want to *add* a new item. The game finds sounds by name.
* **Don't save `.wav` files as MP3/ADPCM.** Use PCM WAV. Any sample rate is accepted, but 22050 Hz mono matches the
  original sound effects.
* **Don't edit `entries\*.bin` and expect them to be installed.** They are for research only; the toolkit
  doesn't import single raw entries.
* **Don't redistribute** game files or the community patches. Share your own changes and link to the
  official patch site.

## ⚠️ Untested / unknown

* **Mods have not been tested in-game by the toolkit author yet** (the development machine can't run Direct3D 9).
  Please report your results in [Issues](https://github.com/GammaAleph/hwbt-toolkit/issues).
* Whether the engine has fixed-size load buffers that very large banks could overflow.
* Whether **new** sound or phrase items (not replacements) can be used by the game. Nothing references them yet.
* The internal formats of models, materials and animations (`entries\*.bin`) are only partly known.

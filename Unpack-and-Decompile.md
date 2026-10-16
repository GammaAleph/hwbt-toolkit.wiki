# Unpack and Decompile

**Unpack archive…** extracts the 2,141 files of the game archive as they are.

**Unpack and decompile…** also unpacks what is inside those files into readable formats. This
needs about 1.5 GB per data folder (`Data` and `lData`) and takes a few minutes.

```
<output>\Data\
  files\                         all archive files, unchanged
  decompiled\
    arc\<BANK.ARC>\index.txt     every entry of the bank: type, size, name, texture format and mips
    arc\<BANK.ARC>\textures\     textures as PNG or TGA (see "Convert all textures to PNG")
    arc\<BANK.ARC>\models\       3D models: <BANK>.obj + .mtl (textures from ..\textures\), for Blender
    arc\<BANK.ARC>\entries\      everything else as raw .bin (models, meshes, materials, animations…)
    texts\TEXTxxxx.txt           text tables
    sounds\<BANK>\*.wav          sound effect banks
    speech\<BANK>\*.ogg          commentator speech, one file per take
    music\*.OGG + index.txt      music tracks and where each one plays (menu / race / results)
    README.txt
```

## What can go back into the game?

| Decompiled | Back into the game? |
|---|---|
| `textures\*.png` / `*.tga` | ✅ via `mods\X\BANK.ARC\` |
| `texts\*.txt` | ✅ via `mods\X\TEXTxxxx.txt` |
| `sounds\BANK\*.wav` | ✅ via `mods\X\BANK.HDR\` |
| `speech\BANK\*.ogg` | ✅ via `mods\X\BANK.HDR\` |
| `music\*.OGG` | ✅ put a track with the same name into `mods\X\` |
| `models\*.obj` | ❌ export only (since v1.4): open in Blender with *File > Import > Wavefront (.obj)*. Cars come assembled (body + 4 wheels); `_LODX_GRA` banks give `_lod1`, `_lod2`, `_lod3`. Importing edited models is not supported yet, see ⚠️ [Experimental](Experimental) |
| `entries\*.bin` | ❌ for research only. Replace the whole `.ARC` if you edited one with a hex editor |
| `files\*` | ✅ any file can be replaced as a whole |

Videos (`.WMV`) are not copied to `decompiled\`, because they are the same files as in the game's `videos\` folder.

## Command line

```
hwbt unpack-all "C:\...\Hot Wheels\Data" D:\hwbt_out [--dds] [--png]
hwbt decompile  D:\already_unpacked D:\hwbt_out [--dds] [--png]
```

`--dds` also writes every texture as DDS. `--png` writes `.tga`-named textures as PNG too.

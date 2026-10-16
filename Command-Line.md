# Command Line

`hwbt.exe` without arguments opens the window. With arguments it works as a console tool. `hwbt help` lists
every command.

`<Data>` is a folder containing `CDFILES.DAT` and `ARCHIVE0.AR`: `…\Hot Wheels\Data` or `…\Hot Wheels\lData`.

## Archive

| Command | Description |
|---|---|
| `hwbt info <Data>` | archive summary |
| `hwbt list <Data>` | list all files |
| `hwbt unpack <Data> <out> [mask]` | extract files (mask: `*.OGG`, `TEXT00*.LDA`…) |
| `hwbt unpack-all <Data> <out> [--dds] [--png]` | unpack + decompile everything |
| `hwbt decompile <unpacked> <out> [--dds] [--png]` | decompile an unpacked folder |
| `hwbt pack <Data> <modDir> <out>` | build a **new** `CDFILES.DAT` + `ARCHIVE0.AR` with a mod |
| `hwbt patch <Data> <modDir> [modDir2…]` | patch in place (with backup; re-running re-applies) |
| `hwbt repack <Data> <modDir> [modDir2…]` | rebuild in place without the replaced files, original kept as `ARCHIVE0.AR.hwbt_original` (⚠️ [Experimental](Experimental)) |
| `hwbt restore <Data>` | restore the original (keeps the backup) |
| `hwbt uninstall <Data>` | restore and delete the backup |
| `hwbt install-mods <GameDir> <modsRoot> [--rebuild]` | install every sub-folder of `modsRoot` into `Data` and `lData` (`--rebuild`: rebuild the archives, see above) |
| `hwbt uninstall-mods <GameDir>` | restore both archives |

## Texts

| Command | Description |
|---|---|
| `hwbt lda2txt <file.LDA or folder> [out]` | `.LDA` → `.txt` |
| `hwbt txt2lda <file.txt> [out.LDA]` | `.txt` → `.LDA` |

## Textures

| Command | Description |
|---|---|
| `hwbt arc-list <file.ARC>` | list the entries of a bank |
| `hwbt tex-export <file.ARC or folder> <out> [image\|png\|dds]` | export textures (`image` keeps `.tga`/`.png` as originally named) |
| `hwbt tex-import <file.ARC> <imgDir> [out.ARC]` | import `.png`/`.tga`/`.dds` |

## 3D models

| Command | Description |
|---|---|
| `hwbt model-export <file.ARC or folder> <out> [--png]` | models → `<out>\<BANK.ARC>\<BANK>.obj` + `.mtl` + textures (export only) |

## Fonts

| Command | Description |
|---|---|
| `hwbt font-export <file.ARC> <out> [--dds]` | fonts → `<name>.font\` (`font.txt` + `atlas.png`) |
| `hwbt font-import <file.ARC> <dir> [out.ARC]` | `<name>.font\` folders under `dir` → fonts in the bank |

## Sounds

| Command | Description |
|---|---|
| `hwbt hdr2wav <file.HDR> [out]` | sound bank → `.wav` |
| `hwbt make-soundbank <wavDir> <out.HDR> [template.HDR]` | `.wav` → new or updated sound bank (`out.HDR` + `out.RAW`) |
| `hwbt make-speechbank <oggDir> <out.HDR> <template.HDR>` | `.ogg` → speech bank (`out.HDR` + `out.SPD`) |

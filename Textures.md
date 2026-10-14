# Textures

Textures live inside **arcbanks** (`.ARC` files). Useful banks:

| Bank | Contents |
|---|---|
| `CARNAME_LOD0_GRA.ARC` | car seen up close (body livery, wheels, glass…) |
| `CARNAME_LODX_GRA.ARC` | car seen from far away |
| `A_*.ARC` | menus and interface (car select pictures, buttons, backgrounds) |
| `ZONE*.ARC` | race tracks and environments |
| `*SKY.ARC` | skies |

Each bank's `index.txt` (written by [Unpack and Decompile](Unpack-and-Decompile)) lists every texture with its
size, format and mip-map count, for example:

```
    2  Texture  0x00005520  696340  16AngelsBodyDA.png  [1024x512 DXT3 mips=4] -> textures\16AngelsBodyDA.png
```

## Editing a texture

1. Export it with **Textures ARC → PNG/TGA…** (writes `<BANK.ARC>\*.png|tga`, the same layout a mod uses) or
   **Unpack and decompile…**.
2. Edit the PNG or TGA in any editor (GIMP, Paint.NET, Photoshop, Krita). Keep the alpha channel if there is one.
3. Create a folder **named exactly like the bank** inside your mod and put the changed images there:
   `mods\MyMod\16ANGELS_LOD0_GRA.ARC\16AngelsBodyDA.png`.
   Sub-folders are fine, so you can copy the whole bank folder from *Unpack and decompile*
   (`…\arc\16ANGELS_LOD0_GRA.ARC\textures\*.png`) into `mods\` as it is. Images you didn't change are detected and
   left untouched, and `index.txt` / `entries\` are ignored.
4. Click **Install / uninstall mods**.

> **Low detail (`lData`)**: many `lData` banks have different textures than `Data` (other names, other
> formats). Put the `lData` versions into `mods\MyMod\lData\<BANK.ARC>\`. See
> [Creating Mods: Data and lData](Creating-Mods#data-and-ldata).

## PNG, TGA or DDS?

| You give | The toolkit stores |
|---|---|
| `.png` / `.tga` (also `.bmp`, `.jpg`) | compressed into the **original format** (DXT1/DXT3/DXT5/A4R4G4B4/…) with the **original mip count** |
| `.dds` (legacy header, not DX10) | exactly as it is: format, mip-maps and all |

Use DDS only if you want a *different* format. For example, DXT1 is half the size of DXT3 when you don't need alpha.

### TGA textures

Many textures were made from `.tga` files (their name in the bank ends with `.tga`). They are exported as **TGA**
so you can work with the original format. Tick **Convert all textures to PNG** to get everything as PNG.
Both TGA and PNG can be imported.

## Formats used by the game

| Format | Count | Notes |
|---|---|---|
| A4R4G4B4 | 7661 | 16-bit, 4 bits per channel: interface, small textures |
| DXT3 | 2414 | compressed with sharp alpha: most car and track textures |
| DXT1 | 435 | compressed without alpha (or 1-bit alpha) |
| A8R8G8B8 | 23 | uncompressed 32-bit |
| A1R5G5B5 | 1 | 16-bit, 1-bit alpha |

## High-resolution textures

Each texture stores its own size, so the game accepts larger textures in principle. There are limits:

* **16 MB per texture**, because a bank entry has a 24-bit size field.

  | Size | DXT1 | DXT3/DXT5 | uncompressed |
  |---|---|---|---|
  | 2048×1024 | 1.3 MB ✅ | 2.7 MB ✅ | 10.7 MB ✅ |
  | 2048×2048 | 2.7 MB ✅ | 5.3 MB ✅ | 21 MB ❌ |
  | 4096×2048 | 5.3 MB ✅ | 10.7 MB ✅ | 43 MB ❌ |
  | 4096×4096 | 10.7 MB ✅ | 21 MB ❌ | ❌ |

* **2 GB of memory**: `HOT.exe` is a 32-bit program without *Large Address Aware*.
* **Unknown load buffers**: the engine may load banks into fixed-size buffers. A bank that grows from 3 MB to
  30 MB might crash the game.
* The retail game's largest texture is **1024×512**.

**Recommendation:** start with 2× (for example 2048×1024 for a car body), test in-game, then go further.
The toolkit warns about textures above 2048, textures much bigger than the original, and banks that grew a lot,
and it refuses textures over 16 MB.

## Mip-maps

Mip-maps are smaller copies of a texture that the game uses at a distance. PNG/TGA imports get the **same number
of mip levels as the original**, generated with a box filter. If you use DDS, enable *Generate mip maps* in your
editor; without mip-maps, distant surfaces shimmer.

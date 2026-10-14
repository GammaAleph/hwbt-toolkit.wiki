# Fonts

All menu and HUD text is drawn with **bitmap fonts**: a picture with every character (the *atlas*) plus a
table that says where each character is and how far to move after it.

| Bank | Fonts |
|---|---|
| `A_GLOBAL_FONTSARCHIVE.ARC` | `mediumfont`, `message` |
| `A_MAINMENU_FONTSARCHIVE.ARC` and the other `A_*_FONTSARCHIVE.ARC` | `mainmenu` (big menu font) |
| `A_PCCONFIG_FONTSARCHIVE.ARC` | `mediumfont`, `mainmenu` |
| `GLOBALMENUASSETS.ARC` (+ `_FRE/_GER/_ITA`, `DEBUG`) | `MainHUDFont`, `PosHUDFont` (1st/2nd…), `BonusHUDFont`, `StuntsHUDFont`, `ButtonFont`, `debug` |

The same font often appears in several banks, because each menu screen loads its own copy. Change **every copy**
you want to affect.

## Exporting

**Unpack and decompile** (or the **Fonts ARC → PNG/TXT…** button) writes every font as a folder:

```
decompiled\arc\A_MAINMENU_FONTSARCHIVE.ARC\fonts\mainmenu.font\
    font.txt     glyph table, character codes, spacing
    atlas.png    the character picture
```

## font.txt

```
lineheight 87
header 1 0xFFFF
atlas atlas.png   ; original format DXT3, mips=1
atlassize 2048 1024
space 0x20

# glyph <index> <codes> <x> <y> <w> <h> <width> <advance>   ; character
glyph 32 0x41 1044 0 38 87 38 31   ; A
...
# kern <glyph> <next glyph> <advance>
kern 32 86 27
```

| Field | Meaning |
|---|---|
| `lineheight` | height of a text line in pixels |
| `space` | character code(s) drawn as an empty space |
| `glyph` | `index`: glyph number, 0…252, with no gaps |
| | `codes`: character code(s) that use this glyph, comma separated, `-` = none |
| | `x y w h`: rectangle in the atlas (pixels, in the `atlassize` coordinate space) |
| | `width`: glyph width on screen |
| | `advance`: how far the pen moves after this glyph |
| `kern A B n` | when glyph B follows glyph A, move by `n` instead of A's advance |

Glyph 0 (code `0x01`) is the box the game draws for characters that have no glyph.

## Common edits

* **Restyle the font**: edit `atlas.png` (colours, outline, shapes) and keep the layout. Delete `font.txt` from
  the mod folder if you don't change the metrics.
* **Sharper font**: upscale `atlas.png` **up to 1.5×** (2× crashes the game) and redraw the characters. Keep `atlassize` as it is and the coordinates
  are scaled automatically.
* **Wider or tighter spacing**: change `advance` values or `kern` lines. You can delete `atlas.png` from the mod
  folder to keep the original picture.
* **New characters**: draw them into a free area of the atlas, add `glyph` lines with new indices and free codes
  (0x80–0xFF). The text tables are 8-bit, so a text uses these byte values to show the new glyphs.

## Installing

Start from `mods\_template\` (copy and rename it). Fonts live **inside the bank folder**, exactly as
*Unpack and decompile* writes them:

```
mods\MyFont\Data\arc\A_MAINMENU_FONTSARCHIVE.ARC\fonts\mainmenu.font\font.txt
mods\MyFont\Data\arc\A_MAINMENU_FONTSARCHIVE.ARC\fonts\mainmenu.font\atlas.png
mods\MyFont\lData\arc\A_MAINMENU_FONTSARCHIVE.ARC\fonts\mainmenu.font\...     (low detail, if you need it)
```

Then click **Install / uninstall mods**. The atlas is compressed into the original format (DXT3) automatically. An
`atlas.png` you didn't change keeps the original texture.

**Change a font everywhere at once:** put the `.font` folder into the mod **without a bank folder** above it, for
example `mods\MyFont\Data\mainmenu.font\`. It is applied to every bank that contains a font with that name.
`mainmenu`, for example, is in 14 menu banks, and the log shows `mainmenu.font: font rebuilt in 14 bank(s)`.

## Limits

* ⚠️ **Atlas size: at most 1.5× the original.** Tested in-game: a **1.5×** atlas works, but a **2×** atlas **crashes
  the game**. For example, `mainmenu` is 2048×1024, so stay at or below 3072×1536. The toolkit warns when an atlas is
  larger than 1.5×. If you upscale, keep `atlassize` as it is so the coordinates are scaled for you.
* At most **253 glyphs** per font (codes 0xFE and 0xFF are reserved).
* The whole font must stay under **16 MB**.

# Creating Mods

## How a mod works

A mod is a **folder** inside `mods\` with the same file names the game uses. You never edit the game archive
by hand: the toolkit builds the changed files and patches the archive for you.

```
mods\
  01_BlueCar\
    16ANGELS_LOD0_GRA.ARC\
      16AngelsBodyDA.png        <- texture
  02_Texts\
    TEXT0000.txt                <- English texts
  03_Sounds\
    16ANGELS_SND.HDR\
      h3_4k_2.wav               <- engine sound
    COMM.HDR\
      321GO.ogg                 <- commentator "3, 2, 1, GO"
  04_Music\
    TITLE.OGG                   <- menu music
  _disabled\                    <- ignored (starts with "_")
```

| Put this in the mod folder | What happens |
|---|---|
| `NAME.EXT`, any file from the archive (`TITLE.OGG`, `CAR.ARC`, `…`) | the file is replaced as a whole |
| `TEXTxxxx.txt` | compiled into `TEXTxxxx.LDA`, see [Texts](Texts) |
| folder `NAME.ARC\` with `.png` / `.tga` / `.dds` | the textures are put into the original bank, see [Textures](Textures) |
| folder `NAME.HDR\` with `.wav` | the sound bank is rebuilt |
| folder `NAME.HDR\` with `.ogg` | the speech bank is rebuilt |
| folder `NAME.ARC\FONT.font\` with `font.txt` / `atlas.png` | the font is rebuilt, see [Fonts](Fonts) |

**Always use the names that [Unpack and Decompile](Unpack-and-Decompile) produces.** A file whose name the game
doesn't know is skipped, with a message in the log.

## Workflow

1. **Unpack and decompile…** the game into a working folder.
2. Copy only the files you want to change into `mods\YourMod\`, keeping their names.
3. Edit them (image editor, text editor, audio editor).
4. In the toolkit, tick the mods you want and click **Install / uninstall mods**.
5. Start the game and test.
6. Click **Restore original** at any time to get the untouched game back.

## What "Install / uninstall mods" does

1. Before the first installation it saves `CDFILES.DAT` as `CDFILES.DAT.hwbt_backup` and records the archive size.
2. **Every installation starts from the original state**, so you can re-install as often as you like and the
   archive doesn't keep growing.
3. It builds the changed files: compiles texts, compresses textures into the original bank, rebuilds sound banks.
4. It **appends** them to the end of `ARCHIVE0.AR` and points `CDFILES.DAT` to the new copies. The original data
   stays where it was.
5. It applies the same to `Data\` (high detail) and `lData\` (low detail).

**Restore original** cuts the appended data off and restores the index. The game is then byte-for-byte identical
to the original.

## The mod template (decompile layout)

The toolkit keeps an empty **`mods\_template\`** (the leading `_` means it is never installed). Copy it, rename
the copy, and put your changed files into it. It is laid out exactly like the output of **Unpack and decompile**:

```
mods\MyMod\
  Data\                                    <- high detail
    arc\<BANK.ARC>\textures\<name>.png     textures (.png / .tga / .dds)
    arc\<BANK.ARC>\fonts\<name>.font\      fonts
    texts\TEXTxxyy.txt                     texts
    sounds\<BANK>\<name>.wav               sound effects
    speech\<BANK>\<name>.ogg               commentator
    music\<TRACK>.OGG                      music
    files\<NAME>                           any archive file, replaced as a whole
  lData\                                   <- low detail, same layout
  <anything outside Data\ and lData\>      <- installed into both
```

So you can copy straight from the decompile output, even **whole folders**. Files identical to the game are
detected and skipped, and only what you edited is installed.

## Data and lData

The game keeps two copies of its data: `Data\` (high detail) and `lData\` (low detail). A full comparison of the
PC release shows what differs:

| Files | Data vs lData |
|---|---|
| 288 of 1820 `.ARC` banks | **different**: low-detail models and textures with other names, sizes and formats |
| 17 zone sound banks (`ZONE*.HDR/.RAW`) | **different**: other sounds and sample rates |
| music `.OGG`, commentary `.SPD` | the same audio (only the Ogg container serials differ) |
| texts, shaders, videos, car engine sounds | identical |

For example, `lData\BRUTALISTIC_LOD0_GRA.ARC` has `Brutalistic-body-D`, while `Data` has `Brutalistic-body-DA`.
So textures, models and zone sounds need their own `lData\` version (take it from the `lData\` decompile
output); texts and music can go into the mod folder itself. When images don't match a bank, the log lists the
textures the bank really has.

## Several mods

The mod list in the window shows every folder in `mods\`. Ticked mods are installed. If two mods change the same
file, **the one lower in the list (alphabetically later) wins**. Name folders `01_…`, `02_…` to control the
order.

## Sharing a mod

Zip your mod folder and share it. Other people unzip it into their `mods\` and click **Install / uninstall mods**.
Only share **your own work**: don't redistribute full game files, and don't redistribute the community patches
(link to the [official website](https://hot-wheels-beat-that-revival.com/) instead).

# HWBT Toolkit Wiki

**HWBT Toolkit** is a modding toolkit for **Hot Wheels: Beat That!** (PC, Eutechnyx 2007). It unpacks and repacks
the game archives, converts textures, texts and sounds, and installs mods with one-click rollback.

> 🇷🇺 Русская версия руководства: **[Руководство на русском](Russian-Guide)**

> ℹ️ These pages describe **v1.4**. Not everything is fully tested in the game yet: see ⚠️ [**Experimental**](Experimental).

## ❤️ Support the original authors

* **Kyubikkumasuta** made the **Beat That! Revival** community patches (restored music, controller support,
  look-behind camera…). Please support the author on the official website:
  **https://hot-wheels-beat-that-revival.com/**
* **Lukas Cone (PredatorCZ)** made **[Technyx](https://github.com/PredatorCZ/Technyx)**. The archive formats were
  researched from its sources.

## Pages

| Page | What's inside |
|---|---|
| [Installation](Installation) | download, requirements, first start |
| [Creating Mods](Creating-Mods) | mod folders and the install/restore workflow |
| [**Do and Don't**](Do-and-Dont) | **what is safe, what breaks the game, and what is untested** |
| [Textures](Textures) | PNG/TGA/DDS, formats, mip-maps, high-resolution limits |
| [Fonts](Fonts) | menu and HUD fonts: atlas, glyph table, spacing, new characters |
| [Texts](Texts) | editing the in-game texts (`TEXTxxxx.LDA`) |
| [Sounds and Speech](Sounds-and-Speech) | sound effects (`.HDR/.RAW`), commentary (`.HDR/.SPD`), music (`.OGG`) |
| [Unpack and Decompile](Unpack-and-Decompile) | getting every game file in a readable form |
| [Community Patches](Community-Patches) | installing the Beat That! Revival patches V1/V2 |
| [Command Line](Command-Line) | all `hwbt` commands |
| [Troubleshooting](Troubleshooting) | common problems and fixes |
| [File Formats](File-Formats) | technical description of the game formats |

## Quick start

1. Download `HWBT-Toolkit-vX.Y.zip` from [Releases](https://github.com/GammaAleph/hwbt-toolkit/releases), unzip it
   and run `hwbt.exe`.
2. Click **Unpack and decompile…** to see what you can change.
3. Create `mods\MyMod\` and put your changed files there (see [Creating Mods](Creating-Mods)).
4. Click **Install / uninstall mods**, play, and click **Restore original** to undo.

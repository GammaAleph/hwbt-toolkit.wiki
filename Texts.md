# Texts

All interface texts are stored in **`TEXTxxyy.LDA`** files:

* `xx` is the language: `00` English, `01` French, `02` German, `03` Italian, `04`, `05`, `06` (other languages);
* `yy` is the table number.

`TEXT0000.LDA` holds most of the English menu texts.

## Editing

1. Convert the table with **Texts LDA → TXT…** (or take it from `decompiled\texts\` after
   [Unpack and Decompile](Unpack-and-Decompile)).
2. Open `TEXT0000.txt` in a text editor that supports UTF-8 (Notepad, Notepad++, VS Code).
3. Change the lines and save.
4. Put the `.txt` into your mod folder: `mods\MyTexts\TEXT0000.txt`.
5. **Install / uninstall mods**.

## File structure

```
#HWBT-LDA lda0 0 0          <- header, do not change
Accelerate                  <- string 0
Brake                       <- string 1
...
```

* **One line is one string.** Don't add or delete lines: the game refers to strings by their number.
* A line break inside a string is written as `\n`, a tab as `\t`, and a backslash as `\\`.
* Keep codes like `#s1` (button icons) and `#*1` (values inserted by the game).

## Limitations

* The tables are **8-bit Windows-1252**, so they hold Latin letters with Western European accents only.
  **Cyrillic, Greek, Asian scripts and other characters are not supported**. The game's fonts have no such
  letters either. A full translation would need new font textures and a different encoding, which is not
  supported yet.
* Very long strings may not fit on the screen. Test in-game.

# Troubleshooting

### "Access denied" / "нет доступа"
The game is in `Program Files`. Accept the offer to restart as administrator, or right-click `hwbt.exe` →
*Run as administrator*.

### "The game (HOT.exe) is running"
Close the game completely (check Task Manager) and try again.

### My change doesn't show up in the game
* Check the log: `! skipped (no such file in archive)` means the name is wrong. Use the names from
  [Unpack and Decompile](Unpack-and-Decompile).
* The game reads `Data\` or `lData\` depending on the detail setting in `DisplayConfig.exe`. The toolkit patches both.
* The texture might be in another bank. Cars use `_LOD0_GRA` up close and `_LODX_GRA` far away.

### The game crashes after installing a mod
1. Click **Restore original** and check that the game works again.
2. Install your mods one by one to find the one that causes it.
3. Typical causes: very large textures (see [Textures](Textures#high-resolution-textures)), a changed number of
   lines in a text file, or a replaced file from a different game version.
4. Please report it in [Issues](https://github.com/GammaAleph/hwbt-toolkit/issues) and attach the log file (see below).

### Saving the log to a file
Tick **Save a log file when installing / uninstalling mods** (since v1.3.2). Every click on **Install / uninstall mods**
or **Restore original** then writes everything the console at the bottom shows, until the job ends, to
`logs\install-mods_<date>_<time>.log` (or `restore-original_…`) next to `hwbt.exe`. If that folder is read-only
(for example inside `Program Files`), the log goes to `%APPDATA%\HWBT-Toolkit\logs\`. The file also lists the toolkit
version, the game and mods folders and the checked mods, so it is the best thing to attach to a bug report.

### "an arcbank entry can hold at most 16 MB"
The texture is too big. Make it smaller, or save it as DXT1 `.dds`.

### "String contains characters not available…"
The text uses letters the game can't display (for example Cyrillic). See [Texts](Texts#limitations).

### "Archive is shorter than at backup time"
`ARCHIVE0.AR` was replaced, for example by a game repair or reinstall, while the backup was still from before.
Delete `CDFILES.DAT.hwbt_backup` and `hwbt_backup.txt` from `Data\` and `lData\` **only if the game files are
original again**, then install the mods anew.

### The community patch installer says "HOT.exe build is not recognised"
Your `HOT.exe` is a version the patch author doesn't support, or it was modified by something else. See
[Community Patches](Community-Patches) and the
[official website](https://hot-wheels-beat-that-revival.com/).

### Windows SmartScreen warns about hwbt.exe
The program isn't code-signed. Choose *More info → Run anyway*, or build it yourself from source
(see [Installation](Installation#building-from-source)).

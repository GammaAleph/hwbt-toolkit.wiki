# Installation

## Requirements

* Hot Wheels: Beat That! for **PC** (English retail; other PC releases use the same archive format).
  The console versions use different formats and are **not** supported.
* Windows 7 or newer with **.NET Framework 4.5+**, which is built into Windows 8, 10 and 11.
* About **4 GB of free space** if you want to unpack and decompile everything.

## Install

1. Download `HWBT-Toolkit-vX.Y.zip` from [Releases](https://github.com/GammaAleph/hwbt-toolkit/releases).
2. Unzip it anywhere, for example `D:\HWBT-Toolkit`. It doesn't have to be inside the game folder.
3. Run `hwbt.exe`. The program finds the game in its default folder
   (`C:\Program Files (x86)\Activision Value\Hot Wheels`). If yours is elsewhere, select it with **…** next to
   *Game folder*.
4. Choose the language (English / Русский) at the top of the window.

## Administrator rights

The game usually lives in `Program Files`, where writing needs administrator rights. When the toolkit gets
"access denied", it offers to restart itself as administrator. You can also right-click `hwbt.exe` →
*Run as administrator*.

## Folder layout

```
HWBT-Toolkit\
  hwbt.exe
  mods\            <- your mods, one sub-folder per mod
    _example\      <- folders starting with "_" are ignored
  community\       <- community patches are downloaded here
  docs\            <- file format documentation
```

## Building from source

You don't need Visual Studio. The build uses the C# compiler that ships with Windows:

```bat
git clone https://github.com/GammaAleph/hwbt-toolkit.git
cd hwbt-toolkit
build.bat
```

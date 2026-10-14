# File Formats

The full technical description is in the repository:

* 🇬🇧 **[docs/FORMATS.md](https://github.com/GammaAleph/hwbt-toolkit/blob/main/docs/FORMATS.md)**
* 🇷🇺 **[docs/FORMATS.ru.md](https://github.com/GammaAleph/hwbt-toolkit/blob/main/docs/FORMATS.ru.md)**

## Overview

| File | Format | Status |
|---|---|---|
| `CDFILES.DAT` | archive index (`filC`, version 5) | fully known: read and write |
| `ARCHIVE0.AR` | file data, 2048-byte aligned, space padding | fully known: read and write |
| `.ARC` | arcbank (`ARCC`): textures, models, materials… | layout and textures known; models partly |
| `.LDA` | string tables (`lda0` cp1252 / `lda1` UTF-16) | fully known: read and write |
| `.HDR` + `.RAW` | sound banks (`snda`), 16-bit PCM | fully known: read and write |
| `.HDR` + `.SPD` | speech banks (`spea`), Ogg Vorbis streams | fully known: read and write |
| `.OGG` | music, Ogg Vorbis | standard |
| `.WMV` | videos | standard |
| `.FX` / `.FXC` / `.FXH` | HLSL shaders: source / compiled | standard |

The archive and arcbank formats were researched from **[Technyx](https://github.com/PredatorCZ/Technyx)** by
**Lukas Cone (PredatorCZ)**. Thank you!

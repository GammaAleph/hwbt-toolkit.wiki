# Sounds and Speech

The game has three kinds of audio:

| Kind | Files | How to mod |
|---|---|---|
| **Music** | `TITLE.OGG`, `ZONE1.OGG` … `ZONE4R.OGG` | put a new `.OGG` with the same name into the mod |
| **Sound effects** (engines, impacts, menus) | `NAME.HDR` + `NAME.RAW` | folder `NAME.HDR\` with `.wav` files |
| **Commentator speech** | `COMM*.HDR` + `COMM*.SPD` | folder `COMM.HDR\` with `.ogg` files |

## Music

The music tracks are plain Ogg Vorbis files. Encode your track as `.ogg` (Audacity: *Export → Ogg Vorbis*) and name
it like the track you replace:

* `TITLE.OGG`: main menu
* `ZONE1.OGG` … `ZONE4.OGG`, `ZONEx2/3/4.OGG`, `ZONExBA.OGG`: race music per zone
* `ZONE1R.OGG` … `ZONE4R.OGG`: results screen

[Unpack and Decompile](Unpack-and-Decompile) copies all 25 tracks to `decompiled\music\`, with an `index.txt`
that says where each track plays. That list comes from the game's music index banks `MUSICARC`, `IGMUSICARC`
and `RESULTSMUSIC`.

Install the community patch V1/V2 as well: the retail game doesn't play some music correctly.

## Sound effects

[Unpack and Decompile](Unpack-and-Decompile) writes each bank to `decompiled\sounds\BANK\*.wav`. For example,
`16ANGELS_SND` holds the engine sounds of the car *16 Angels*:

```
decompiled\sounds\16ANGELS_SND\h3_4k_2.wav
decompiled\sounds\16ANGELS_SND\h3_5k_3.wav
```

The **Sounds HDR → WAV/OGG…** button does the same for the banks you select (sound and speech), writing them into
`<BANK>.HDR\` folders that can be copied into a mod as they are.

To replace a sound, create `mods\MyMod\16ANGELS_SND.HDR\` and put the new `.wav` there **with the same name**.
On **Install / uninstall mods** the toolkit rebuilds `16ANGELS_SND.HDR` and `16ANGELS_SND.RAW`.

* Use **PCM WAV**. 8/16/24/32-bit and float are converted to 16-bit.
* Stereo is mixed down to mono when the original is mono.
* The sample rate of your file is stored in the bank. The originals are 22050 Hz.
* A `.wav` with a new name is **added** as a new sound, but the game won't play it unless something references it.

From the command line you can also build a brand-new bank:

```
hwbt make-soundbank <folder with .wav> MYBANK.HDR [template.HDR]
```

## Commentator speech

`COMM.HDR/.SPD` (English), `COMM_FRENCH`, `COMM_GERMAN` and `COMM_ITALIAN` hold the commentator. There are 59
phrases with 110 takes, written as `decompiled\speech\COMM\*.ogg`:

```
321GO.ogg          one take
1Left_1.ogg        phrase "1Left", take 1
1Left_2.ogg        phrase "1Left", take 2
```

To replace a line, put an Ogg Vorbis file with the same name into `mods\MyMod\COMM.HDR\`. The toolkit rebuilds
the `.SPD` and the stream tables, including offsets and durations. The originals are 44100 Hz.

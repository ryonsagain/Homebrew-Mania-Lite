# Homebrew Mania Lite — Nintendo 3DS & DSi

A native, offline four-panel rhythm game developed by **Ryonsagain**, with AI assistance. Inspired by [StepMania](https://github.com/stepmania/stepmania), [ITGmania](https://github.com/itgmania/itgmania) and [Simply Love](https://github.com/Simply-Love/Simply-Love-SM5).

## Choose your console

- **Nintendo 3DS / 2DS:** [Homebrew Mania Lite v1.1](https://github.com/ryonsagain/Homebrew-Mania-Lite/releases/tag/v1.1) — CIA or 3DSX.
- **Nintendo DSi:** [Homebrew Mania Lite DSi v1.0](https://github.com/ryonsagain/Homebrew-Mania-Lite/releases/tag/dsi-v1.0) — NDS and required SD card assets.

These are separate native builds. Choose the release for your system.

## Nintendo DSi — download and install

1. Download the SD ZIP from the [DSi v1.0 release](https://github.com/ryonsagain/Homebrew-Mania-Lite/releases/tag/dsi-v1.0).
2. Extract the **entire ZIP** to the root of your DSi SD card. Keep the included `StepMania` folder; copying only the NDS omits required assets. Merge with any existing StepMania folder rather than deleting it.
3. Launch the NDS in **DSi mode** through your compatible homebrew launcher.
4. Add your own or authorized song packs to `StepMania/Songs/`.

The DSi edition supports SM/SSC dance-single charts, native Ogg Vorbis, MP3 and PCM WAV playback, dual-screen gameplay, 16 noteskins and local records. No external audio converter is required for supported files. Make sure the chart's `#MUSIC` tag matches its audio filename. Fresh settings use a +170 ms global offset and an 80 px screen gap; existing settings are preserved.

## Nintendo 3DS / 2DS — download and install

Get the [3DS v1.1 release](https://github.com/ryonsagain/Homebrew-Mania-Lite/releases/tag/v1.1). The following installation, content and control instructions describe the 3DS edition.

- **CIA:** Copy the CIA to your SD card, install with FBI, and launch from the HOME Menu on a homebrew-enabled system.
- **3DSX:** Extract the ZIP directly to the root of your SD card. Launch Homebrew Mania Lite from the Homebrew Launcher. Keep its .3dsx and .smdh together.

Both formats contain the same gameplay and optional 800px mode. On systems with a 3D slider, leave 800px mode Off and raise the slider during gameplay to bring the arrows forward against the banner. The game also runs in standard 2D with the slider off or on 2DS hardware. Original 3DS/2DS compatibility is intended; hardware performance may differ by model.

### New in v1.1

- **Options → Visual Options → 800px Mode:** native 800 × 240 top-screen rendering in 2D on supported models, including New 2DS XL. This setting is saved and is unavailable on the original 2DS. Turn it Off to restore the normal display and stereoscopic 3D support.
- Holds dim during release grace and return to full brightness when repressed. Dropped holds and holds completed within grace retain their scrolling tail animation through the receptor.
- Hold and roll tail caps finish smoothly in normal and reverse scroll. Judgment windows, grace periods, and scoring are unchanged.

## Adding songs

1. Launch the game once to create the **StepMania** folder, or create it manually at the root of your SD card.
2. On your computer, extract your own or authorized StepMania song packs.
3. Copy each pack into **StepMania/Songs** on the SD card. Keep the song folders intact, including their charts, audio and optional artwork.
4. Safely eject the SD card. Launch Homebrew Mania Lite and select **Gameplay**.
5. Press **Y** on the song selection screen to rescan your song library. Repeat this after adding or removing songs.

### Folder structure

```text
SD card/
├── 3ds/
│   └── Homebrew-Mania-Lite/
│       ├── Homebrew-Mania-Lite.3dsx
│       └── Homebrew-Mania-Lite.smdh
└── StepMania/
    └── Songs/
        ├── My Song Pack/
        │   ├── Song One/
        │   │   ├── Song One.sm
        │   │   ├── Song One.ogg
        │   │   └── banner.png
        │   └── Song Two/
        │       ├── Song Two.ssc
        │       └── Song Two.mp3
        └── Another Pack/
            └── Song Three/
                ├── Song Three.sm
                └── Song Three.wav
```

The 3ds folder above is only needed for the 3DSX installation; CIA users use the same StepMania/Songs folder.

### Supported content

- Charts: .sm and .ssc containing four-panel **dance-single** charts.
- Audio: Ogg Vorbis (.ogg), MP3 (.mp3), or mono/stereo 16-bit PCM WAV (.wav).
- Optional song banners: PNG or JPEG, referenced by the chart's #BANNER tag.
- The chart's #MUSIC tag must point to the correct audio file.
- Background videos are not used. You can omit video files from copied song folders to save SD card space.
- Song downloads, GrooveStats and multiplayer are not included. No copyrighted songs or song packs are bundled.

If a song does not appear, confirm that it is extracted into the correct folder, contains a dance-single chart, and press Y to rescan. If it cannot play, check the chart's audio filename and format. A working homebrew DSP audio setup is required.

## Controls

| Action | Control |
| --- | --- |
| Browse songs | D-pad Up/Down |
| Change difficulty | D-pad Left/Right |
| Select song or expand pack | A |
| Open modifiers during song confirmation | A |
| Start song from confirmation or modifiers | START |
| Rescan songs | Y (song selection) |
| Options | SELECT (song selection) |
| Back to main menu | B (song selection) |
| Hit Left / Down / Up / Right | D-pad or Y / B / X / A |
| Give up during song | Hold START for 1.5 seconds |

## Features

- Four-panel ITG+ gameplay across both screens.
- Stereoscopic top-screen arrows and receptors; optional 800px 2D mode.
- Adjustable scroll speed, screen gap, timing offset, modifiers and noteskins.
- Holds, rolls, mines and local personal records.
- Evaluation with judgment breakdowns, timing distribution and life graphs.
- Offline single-player, with banner-only backgrounds.

## Other Homebrew Mania editions

- [Homebrew Mania for PS3](https://github.com/ryonsagain/Homebrew-Mania-PS3) — [Releases](https://github.com/ryonsagain/Homebrew-Mania-PS3/releases)
- [Homebrew Mania for PS4](https://github.com/ryonsagain/Homebrew-Mania) — [Releases](https://github.com/ryonsagain/Homebrew-Mania/releases)
- [Homebrew Mania for PS5](https://github.com/ryonsagain/Homebrew-Mania-PS5) — [Releases](https://github.com/ryonsagain/Homebrew-Mania-PS5/releases)

For big-screen gameplay and dance-pad play, check out the PlayStation editions on compatible homebrew-enabled consoles.

## Acknowledgements

- Ryonsagain — Homebrew Mania
- Luna Arrows / Starburst — creative design with ChatGPT (OpenAI)
- [StepMania](https://github.com/stepmania/stepmania) — foundational four-panel rhythm game, chart formats and gameplay conventions. [Website](https://www.stepmania.com/).
- [ITGmania](https://github.com/itgmania/itgmania) — gameplay, timing and evaluation reference. [Website](https://www.itgmania.com/).
- [Simply Love](https://github.com/Simply-Love/Simply-Love-SM5) — theme, interface and visual design reference.
- devkitPro, libctru, Citro2D and Citro3D

Independent homebrew project. Not affiliated with Nintendo or the projects that inspired it.

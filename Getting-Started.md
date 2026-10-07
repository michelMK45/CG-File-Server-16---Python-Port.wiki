## Getting Started

1. Download the latest `Server16Python.exe` from [Releases](https://github.com/michelMK45/CG-File-Server-16---Python-Port/releases) — or run it from source, see [Running From Source](Developers#running-from-source) further down.
2. Point it to your `FIFA 16.exe` if it isn't auto-detected.
3. Let it detect the game folder and related `FSW`, `StadiumGBD`, `ScoreBoardGBD`, `TVLogoGBD`, `MoviesGBD`, and other data folders.
4. Start FIFA 16, then use the tool in normal window mode or arm the in-game overlay.

A small splash window (app icon, version and a spinner) appears while the app starts and again while it closes; the single-file `.exe` shows a static one while it unpacks itself.

The app stores local settings in `runtime/settings.json` and reads/writes Server 16 assignment data from `FSW/settings.ini` inside the detected FIFA 16 folder.

**Requirements to run:** Windows, FIFA 16 installed locally.

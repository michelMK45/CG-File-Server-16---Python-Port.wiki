## Expected FIFA Folder Layout

The runtime resolves mod folders from the selected `FIFA 16.exe` directory:

```text
FIFA 16/
  FSW/
    settings.ini
    NoSeats.rx3
    adboards/
    balls/
    Camera/
    Chants/
    GoalNet/
    Goalpost/
    Images/
      PitchMowPattern/
      Nets/
      Police/
    Kits/
    Nav/
    NetMesh/
    Nets/
    net_physics.json      (optional)
    PitchMowPattern/
    Police/
    Referee/
    ScoreBoard/
    ScoreBoardDefaults/   (optional)
    Stadium/
    TVLogo/
    Wipe/
  StadiumGBD/
    render/
      thumbnail/
        stadium/
  ScoreBoardGBD/
  TVLogoGBD/
  MoviesGBD/
  data/
    ui/
      cgfs16/             (written by Server 16 for the in-game menu)
  _cgfs16_ingame/         (in-game menu install state and backups)
  plugins/                (FIFA Plugin Loader .asi files and their inis)
  winmm.dll               (FIFA Plugin Loader, third-party, optional)
  dinput8.dll             (dinput8 L9, third-party, optional)
  dinput8_L9.ini
  cl.ini
```

`FSW/ScoreBoardDefaults/` is optional: it holds your "normal" crests and fonts, with the same layout as `data/ui`, so they come back after a match with a scoreboard pack — see [Scoreboard crests restored after the match](Scoreboards#scoreboard-crests-restored-after-the-match).

`data/ui/cgfs16/` and `_cgfs16_ingame/` only exist once the [in-game CGFS16 menu](In-Game-Menu) is installed from the Set Up tab. Don't edit them by hand: **Uninstall in-game menu** uses `_cgfs16_ingame/` to put back the game files the menu changed.

`plugins/` is managed from the [Plugins tab](Plugins). The `dinput8` files are only used for [substitutions and bench size](Substitutions), and `cl.ini` and `FSW/net_physics.json` for [Net tension (all)](Stadium-Net-Values#net-tension-all).

For pitch, net, and police assets, the current code supports both the root `FSW` folders and the older `FSW/Images` folders:

```text
FSW/PitchMowPattern/
FSW/Nets/
FSW/Police/

FSW/Images/PitchMowPattern/
FSW/Images/Nets/
FSW/Images/Police/
```

Runtime bootstrap copying prefers the root `FSW/PitchMowPattern`, `FSW/Nets`, and `FSW/Police` folders when they exist. The stadium assignment dialog uses the `FSW/Images/...` folders first for selector values and preview PNGs, then falls back to the root folders.

`FSW/NetMesh/` holds the goal net pattern packs, one folder per pack — see [Net Mesh Packs](Net-Mesh#net-mesh-packs). It is separate from `FSW/Nets/`, which feeds the **Net** dropdown.

In both the `Assign Stadium` window and the Settings Editor's Stadium Settings tab, the Police / Pitch Mow Pattern / Net / Goalpost Model / Goalpost Texture / Net Mesh dropdowns each have a small button beside them. It opens a grid with every available option shown as its preview image plus its name, select a single assigned stadium first, same as for the dropdowns. Goalpost Texture previews are rendered on demand from each pack's `.rx3`, so they fill in one by one the first time the grid opens; already-rendered ones are reused afterwards.

## TV Logo Packs

TV Logo packs work like [scoreboard packs](Scoreboards): each one is a folder you drop into `TVLogoGBD/`, then bind to a team/round/tournament from the Settings Editor or the quick "Assign" dialogs.

```text
TVLogoGBD/<pack name>/
```

- Assigned via `[TVLogo]` / `[DerbyTvLogo]` / `[HomeTeamTvLogo]` (see [Derby Assignments](Derby-Assignments) for the fixture-specific one).
- Falls back to the vanilla default under `FSW/TVLogo` whenever nothing is assigned or the module is disabled, so turning the module off never leaves the game without a logo.
- Requires the **TvLogo** module enabled in the [Modules card](Dashboard-Modules).
- TV logos can also be assigned from FIFA's own screens with the [in-game CGFS16 menu](In-Game-Menu#scoreboard-and-tv-logo) (R3 on the match hub).

See also: [Scoreboard packs](Scoreboards) · [Movie packs](Movies) · [Derby Assignments](Derby-Assignments) · [Assignment & Settings Editors](Features-Overview#assignment--settings-editors)

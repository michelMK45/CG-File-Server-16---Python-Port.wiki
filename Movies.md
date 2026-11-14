## Movie Packs

Movie packs are one of the core per-match assets, alongside [stadiums](Stadium-Loading): each one is a folder you drop into `MoviesGBD/`, then bind to a team/round/tournament from the Settings Editor or the quick "Assign" dialogs.

```text
MoviesGBD/<pack name>/
  bootflowoutro.vp8
  bumper.big
```

- The folder holds `bootflowoutro.vp8` (the pre-match intro movie) and/or `bumper.big` (the competition bumper).
- Assigned via the "Assign Movie" dialog or the Settings Editor's Movies/TeamMovies/DerbyMatch tabs, by round, tournament, derby match, or home team — see [Assignment & Settings Editors](Features-Overview#assignment--settings-editors) for the embedded video preview that dialog shows, and [Derby Assignments](Derby-Assignments) for the fixture-specific one.
- If a stadium has its own `StadiumMovie.vp8`/`StadiumBumper.big` (see [Stadium Folder And Archive Loading](Stadium-Loading)), that takes priority over a Movie assignment for that match.
- Falls back to the vanilla default under `FSW/Nav` whenever nothing is assigned or the module is disabled, so turning the module off never leaves the game without a movie.
- Requires the **Movies** module enabled in the [Modules card](Dashboard-Modules).
- Movies can also be assigned from FIFA's own screens with the [in-game CGFS16 menu](In-Game-Menu#movies) (R3 on the match hub), where the pack's intro plays muted as the preview.

See also: [Scoreboard packs](Scoreboards) · [TV Logo packs](TV-Logos) · [Derby Assignments](Derby-Assignments)

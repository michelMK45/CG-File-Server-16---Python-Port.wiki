## Scoreboard Packs

Scoreboard packs are one of the core per-match assets, alongside [stadiums](Stadium-Loading): each one is a folder you drop into `ScoreBoardGBD/`, then bind to a team/round/tournament from the Settings Editor or the quick "Assign" dialogs, exactly like stadiums.

```text
ScoreBoardGBD/<pack name>/
```

- Each `ScoreBoardGBD/<pack name>/` folder is assigned per round, tournament, derby match, or home team from the "Scoreboard" tab/section of the Settings Editor (`[Scoreboard]`/`[DerbyScoreBoard]`/`[HomeTeamScoreBoard]`) — see [Derby Assignments](Derby-Assignments) for the fixture-specific one.
- Folders and `.zip`/`.rar` archives are both supported, the same as stadiums.
- A scoreboard pack can optionally ship per-TV-logo variant subfolders (matching whichever [TV Logo](TV-Logos) the current match resolved to) — if one exists it's used instead of the pack's own top level.
- With no assignment, the vanilla default scoreboard stays active. It falls back to the vanilla default under `FSW/ScoreBoard` whenever nothing is assigned or the module is disabled, so turning the module off never leaves the game without a scoreboard.
- Requires the **ScoreBoard** module enabled in the [Modules card](Dashboard-Modules).
- Scoreboards can also be assigned from FIFA's own screens with the [in-game CGFS16 menu](In-Game-Menu#scoreboard-and-tv-logo) (R3 on the match hub).

### Scoreboard crests restored after the match

Some scoreboard packs also include team crests (`imgassets/crest*`) or fonts. Before v1.8.0 these changed FIFA's menus permanently: the pack's crests stayed in team selection and everywhere else after the match. Now every pack file outside `game/` is tracked, and the original is put back:

- when you enter team selection,
- after a Career or Tournament match, on the hub after the results screen (not at half-time or in the pause menu),
- on the next match that doesn't use that pack (a friendly, another pack, or the ScoreBoard module turned off).

#### Installs that already have pack crests

If your install already has special crests left by earlier versions, Server 16 can't know which files were the "normal" ones. Put your normal files in the optional `FSW/ScoreBoardDefaults/` folder, with the same layout as `data/ui`. For example:

```text
FSW/ScoreBoardDefaults/imgAssets/crest/light/l241.dds
```

Server 16 lays them down under the current pack's files, so they are what comes back after the match.

See also: [TV Logo packs](TV-Logos) · [Movie packs](Movies) · [Derby Assignments](Derby-Assignments) · [Assignment & Settings Editors](Features-Overview#assignment--settings-editors)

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

See also: [TV Logo packs](TV-Logos) · [Movie packs](Movies) · [Derby Assignments](Derby-Assignments) · [Assignment & Settings Editors](Features-Overview#assignment--settings-editors)

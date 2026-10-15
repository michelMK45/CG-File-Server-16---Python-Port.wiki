## Chants Audio Files

Per-team chants are assigned via `settings.ini [chantsid]` (edited from the asset settings
editor) and read from:

```text
FSW/Chants/<folder>/Support/*.mp3
FSW/Chants/<folder>/Complaint/*.mp3
FSW/Chants/<folder>/ClubSong.mp3      (+ ClubSong2.mp3, ClubSong3.mp3 ... optional)
FSW/Chants/<folder>/Entrance.mp3      (+ Entrance2.mp3, Entrance3.mp3 ... optional)
```

- `Support` covers a draw, winning, or losing by 1–2 goals (a different configured volume for
  each case).
- `Complaint` only plays when the team is losing by 3 goals or more — it's normal to rarely hear
  it in a typical match.
- `ClubSong.mp3` is the goal celebration anthem, held for at least 12s (or the track's own
  length if longer) before crowd chants resume.
- `Entrance.mp3` plays for the **home** team only, timed to FIFA's pre-kickoff 3D
  player walkout — see [Team Entrance](Team-Entrance#team-entrance) for the full trigger/fade-out
  behavior. Only used when the `TeamEntrance` module is enabled.
- Both can have numbered variants next to them, picked at random — see
  [Random Goal Songs & Entrance Anthems](Random-Goal-Songs#random-goal-songs--entrance-anthems).

Each `chantsid` entry is a CSV: `folder, vol_draw, vol_winning, vol_losing1, vol_losing2,
vol_complaint, vol_goal, silence_probability, silence_max_seconds, away_chant_probability,
entrance_volume, entrance_delay_seconds`. The last two fields are optional — omitting them (the
older 10-field format) falls back to entrance volume `0.16` and delay `7.0`s.

Video tutorial:

<a href="https://youtu.be/7IsPsG7s-bw">
  <img src="https://img.youtube.com/vi/7IsPsG7s-bw/maxresdefault.jpg" alt="Chants Audio video (click to watch on YouTube)" width="100%">
</a>
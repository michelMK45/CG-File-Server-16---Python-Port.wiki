## Team Entrance

Plays the home team's `Entrance.mp3` during FIFA's pre-kickoff 3D player walkout. The sequence:

1. FIFA enters its competition `TV/bumper` intro — the entrance track is armed but not played yet
   (playing over FIFA's own bumper audio would overlap).
2. The first page transition after the bumper ends (the walkout itself) starts a background wait
   for FIFA's match memory, then the configured delay (default 7s — tune this if the anthem starts
   too early/late for a given competition's intro length), then plays `Entrance.mp3` at the
   configured volume.
3. Regular `Support` chants are held back during this whole window — a static "match started" flag
   during the walkout must not be mistaken for real play.
4. The actual kickoff fades the entrance track out and releases normal crowd audio. Kickoff is
   recognised from FIFA's own play state (the ball is in play after a kick-off was seen) or from
   fast match-clock movement, whichever comes first.

**Support chants wait for kickoff on every match**, with or without an anthem: they stay silent
through the bumper, the walkout, a pause menu and the practice arena, and start about a second
after the ball is in play. This works at any *Half Length* setting. Earlier versions judged
kickoff only by how fast the match clock runs, which never fired on long halves (about 10 minutes
and up) and left the Chants tab on "Waiting for kick-off" for the whole match.

**With the Movies module off** (v1.8.0 fix), FIFA loads the match behind the skill game on the loading screen instead of the TV intro. The anthem used to start on the skill game's instructions screen, and pressing A to play cut it. It now waits for the pre-match scene before playing.

If a team has no `Entrance.mp3` or no `[chantsid]` mapping, the feature silently skips that team
without affecting anything else. Enable/disable it from the Modules card (`TeamEntrance`), and
tune volume/delay from the same chants settings editor used for the rest of `[chantsid]`.

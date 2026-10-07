## Random Goal Songs & Entrance Anthems

A chants folder can hold more than one goal song and more than one entrance anthem. Add numbered
copies next to the originals and one is picked at random — a goal song for **each goal**, an
entrance anthem for **each match**:

```text
FSW/Chants/<folder>/ClubSong.mp3
FSW/Chants/<folder>/ClubSong2.mp3
FSW/Chants/<folder>/ClubSong3.mp3
FSW/Chants/<folder>/Entrance.mp3
FSW/Chants/<folder>/Entrance2.mp3
```

- **Only the name plus a number counts**: `ClubSong.mp3`, `ClubSong2.mp3`, `ClubSong15.mp3`
  (upper/lower case doesn't matter). Anything else is ignored, so `ClubSong_old.mp3`,
  `ClubSong - copy.mp3`, `Entrance2b.mp3` and the `.original.mp3` backups left by **Fix Chant
  Audio Files** never play. The files must sit directly in the folder, not in a sub-folder.
- The numbers don't need to be consecutive, and the un-numbered file is optional: a folder with
  only `Entrance2.mp3` still plays it.
- The pick is plainly random, so the same track can come up twice in a row.
- It applies everywhere those files are used: the away team's goal song (**Away Club Song**
  module) and the folders assigned to a [tournament or round entrance](Tournament-Round-Entrance#tournament--round-entrance).
- Nothing changes in `settings.ini` — the volume and delay of the folder's `[chantsid]` line apply
  to every variant. The Chants tab's status panel and `runtime/server16.log` show which file played
  (`Goal audio started: ClubSong2.mp3`, `Team entrance armed: … track=<folder>/Entrance2.mp3`).
- A folder with a single `ClubSong.mp3` / `Entrance.mp3` behaves exactly as before.

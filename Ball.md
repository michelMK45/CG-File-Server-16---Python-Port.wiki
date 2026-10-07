## Ball Packs

Ball packs follow the shared rules of [Match Asset Packs](Match-Asset-Packs): assigned per round (key = the Round ID the Dashboard shows) from the Settings Editor's **Match Assets** tab, with their own switch in the Dashboard's [Modules card](Dashboard-Modules) (*Game* group).

```text
FSW/balls/<folder>/*.rx3          -> data/sceneassets/ball
```

**File names** (`<id>` = league graphics id):

- `specificball_0_<id>_0.rx3` + `specificball_0_<id>_0_textures.rx3`
- `_4` instead of the last `_0` is the final-match ball.
- A leading team id (`specificball_<team>_<id>_0`) limits it to that home team.
- `.png` previews, `desktop.ini` and `Thumbs.db` are never installed.

Put the `.rx3` files straight into the pack folder using the game's own file names. The simplest pack uses **one id** for all its files — it works for whichever round you assign it to; the id is renamed on install when it differs from the match's.

See [Match Asset Packs](Match-Asset-Packs) for how ids are matched to the match, and how replaced game files are backed up and restored.

See also: [Ball](Ball) · [Referee](Referee) · [Wipe](Wipe) · [Adboard](Adboard)

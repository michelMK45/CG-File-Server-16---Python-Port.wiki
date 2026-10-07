## Referee Packs

Referee packs follow the shared rules of [Match Asset Packs](Match-Asset-Packs): assigned per round (key = the Round ID the Dashboard shows) from the Settings Editor's **Match Assets** tab, with their own switch in the Dashboard's [Modules card](Dashboard-Modules) (*Game* group).

```text
FSW/referee/<folder>/*.rx3        -> data/sceneassets/kit
```

**File names** (`<id>` = league graphics id):

- `kit_6004_5_<id>.rx3` … `kit_6009_5_<id>.rx3` — one file per referee kit number the game may pick (include all you want to see; a missing number falls back to `6004`).
- `_105_` instead of `_5_` is the female-referee kit.
- `specifickit_600x_5_<id>_<home>_<away>.rx3` is a per-fixture kit.
- Referee shares `data/sceneassets/kit` with team kits; those are left alone.
- `.png` previews, `desktop.ini` and `Thumbs.db` are never installed.

Put the `.rx3` files straight into the pack folder using the game's own file names. The simplest pack uses **one id** for all its files — it works for whichever round you assign it to; the id is renamed on install when it differs from the match's.

See [Match Asset Packs](Match-Asset-Packs) for how ids are matched to the match, and how replaced game files are backed up and restored.

See also: [Ball](Ball) · [Referee](Referee) · [Wipe](Wipe) · [Adboard](Adboard)

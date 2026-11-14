## Kits

The **Kits** tab has three subtabs, and each one has its own page in this wiki. Since v1.7.0 they are named **Team**, **Custom Simple** and **Custom Advanced** (Custom Simple and Custom Advanced were called Simple and Advanced before).

| | **Team** | **Custom Simple** | **Custom Advanced** |
|---|---|---|---|
| What it does | Mixes shirt, shorts and socks from the **team's own kits**, in named combinations per team | Applies a ready-made **kit set** (jersey, numbers and UI thumbnail together) in one action | Mixes each piece by hand from any source: jersey, numbers, name color and so on |
| Source files | The team's kits already in the game | `FSW/Kits/<name>/packs/<pack_name>/` | `FSW/Kits/<name>/` |
| Writes | A block in `team_<id>.lua` (no `.rx3` touched) | Kit files copied into `data/` | Mixed `.rx3` and other kit files in `data/` |
| Needs | Revolution Mod V1.3.5 `player.lua` | Nothing extra (numbers/name color need Rev Mod) | Nothing extra (numbers/name color need Rev Mod) |
| In-game | **F12 > Kits > Team Kits** editor, F11 **Team combination** mode, and the [in-game menu](In-Game-Menu#kits)'s **Kits** tab (R3) | **F12 > Kits > Custom Kits**, plus the **F7–F11** hotkeys | Applied from the main window |
| Best for | Home shirt with away shorts, and similar mixes | Dropping in a community kit pack and using it | Building or customizing your own kits |
| Wiki page | [Team Kits](Kit-Team) | [Kit Sets & hotkeys](Kit-Sets) | [Kit Mixer packages](Kit-Mixer) |

### Kit drawings

All three subtabs show a drawing of the kit. Click a drawing to open a larger view. The drawings are cached in `runtime/kit_art_cache`; **Clean Cache** removes them.

Since v1.8.0 the drawings in Kits > Team, Custom Simple, Custom Advanced, the F12 Team Kits editor and the [in-game menu](In-Game-Menu#kits) are **3D**: they are rendered from FIFA 16's own shirt, shorts and sock models with the kit's textures. Each shirt uses its collar type, read from the team's `team_<id>.lua`, or from a `teamkits.txt` export if there is one. The previous flat drawing is used as a fallback. Drawings made by earlier versions are redrawn automatically the first time. Thanks to the forum contributor whose build this comes from.

### Which one do I need?

- **You want to combine a team's existing kits** (for example, the home shirt with the away shorts): go to [Team Kits](Kit-Team).
- **You downloaded a kit pack and want to use it:** go to [Kit Sets & hotkeys](Kit-Sets). Put the pack under `packs/` and pick it in **Custom Simple**.
- **You want to build a kit package or mix pieces from other sources yourself:** go to [Kit Mixer packages](Kit-Mixer) for the `FSW/Kits` folder structure, kit type ids and the optional name-color `.lua` files.

### Shared concepts

- `<name>` is either the team's raw numeric ID or a friendly folder name mapped to that ID in `settings.ini [kitsid]`.
- `kittype` is `0` = home, `1` = away, `2` = keeper, `3` = third.
- The in-game kit keys (F7–F12) can be rebound in **Settings > Controls**, see [Custom Controls](Controls).

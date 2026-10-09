## Kits

Kit Mixer has two tabs, and each one has its own page in this wiki. Both read their source files from `FSW/Kits`.

| | **Simple** | **Advanced** |
|---|---|---|
| What it does | Applies a ready-made **kit set** (jersey, numbers and UI thumbnail together) in one action | Mixes each piece by hand: jersey, numbers, name color and so on |
| Source files | `FSW/Kits/<name>/packs/<pack_name>/` | `FSW/Kits/<name>/` |
| In-game | **Kits** tab in the overlay, plus the **F7–F11** hotkeys | Applied from Kit Mixer |
| Best for | Dropping in a community kit pack and using it | Building or customizing your own kits |
| Wiki page | [Kit Sets & hotkeys](Kit-Sets) | [Kit Mixer packages](Kit-Mixer) |

### Which one do I need?

- **You downloaded a kit pack and want to use it:** go to [Kit Sets & hotkeys](Kit-Sets). Put the pack under `packs/` and pick it in the **Simple** tab.
- **You want to build a kit package or mix pieces yourself:** go to [Kit Mixer packages](Kit-Mixer) for the `FSW/Kits` folder structure, kit type ids and the optional name-color `.lua` files.

### Shared concepts

- `<name>` is either the team's raw numeric ID or a friendly folder name mapped to that ID in `settings.ini [kitsid]`.
- `kittype` is `0` = home, `1` = away, `2` = keeper, `3` = third.


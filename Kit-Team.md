## Team Kits

The **Team** subtab (the first one in **Kits**) mixes shirt, shorts and socks from **a team's own kits**. For example, the home shirt with the away shorts and the third kit's socks. Unlike the two Custom subtabs, it doesn't copy or rewrite any `.rx3` file. It writes a few lines of Lua that the Revolution Mod reads when the match loads.

> Want to apply a downloaded kit pack, or build a kit from other sources? Use [Custom Simple](Kit-Sets) or [Custom Advanced](Kit-Mixer). For a comparison of the three subtabs, see the [Kits overview](Kits).

### Requirements

- The **Revolution Mod V1.3.5** `player.lua` in `data/fifarna/lua/assets`. Install it from the **Set Up** tab; v1.7.0 ships v1.3.5. An older `player.lua` (V1.0, for example) can't apply combinations, so the tab, the F12 editor and the F11 mode turn read-only and say why. If you are using a patch like **FIP** you don't have to worry about this.
- Kit drawings are only made from loose kit files in `data/sceneassets/kit/kit_<team_id>_<kittype>_<tourn_id>.rx3`. A team without loose kits gets grey drawings. Its combinations still work if the kits are in the game's archives. Running the [Assets Extractor](Assets-Extractor#assets-extractor-details) once (Kit Textures) gives every team loose kits on a **vanilla** install.

### Using the Team tab

1. Pick a team (team ID or the **Pick Team** dialog).
2. In the **combination strip**, click **New** to create a combination, or click an existing card to edit it. **Duplicate**, **Rename** and **Delete** work on the selected card. Drag the strip to scroll it; the mouse wheel scrolls the page.
3. In the editor, choose:
   - **Kit the game asks for**: the kit slot that is replaced by the mix (0 = home, 1 = away, 2 = keeper, 3 = third, and so on).
   - **Tournament**: `0` = any competition, or a tournament ID for a tournament kit.
   - **Shirt from kit / Shorts from kit / Socks from kit**: which of the team's kits each garment comes from.
4. Click **Add / Update Mix**. A combination can hold several mixes, one per kit slot. **Remove Selected Mix** removes one.
5. Choose which combination each side wears with **Home uses** and **Away uses** (**Original kits** = no mix).
6. Optionally force a keeper kit per side with **Home goalkeeper** / **Away goalkeeper** (**Automatic** = the game decides).

Every change is saved at once to the team's `data/fifarna/lua/assignments/teams/team_<id>.lua` and **applies from the next match**. The first change backs up the untouched file to `teams/kitmixer_backups/team_<id>.lua.bak`.

Each card shows a drawing of the mixed kit. Click any drawing to open a larger view. Since v1.8.0 the drawings are 3D, made from FIFA 16's own kit models with the right collar for each shirt (see [Kit drawings](Kits#kit-drawings)).

<img src="images/kit-mixer-team.png" alt="kit-mixer-team" width="100%">

#### Things to know

- **The side is detected when the match loads.** A team uses its *Home uses* combination when it plays at home and its *Away uses* one away. A team playing itself gets both.
- **A forced goalkeeper** skips the game's colour-clash check for the keeper shirt. The game can still swap the keeper's shorts or socks if they clash.
- **Home and away changing the same kit:** the game keeps one mix per team and kit. The tab warns you when both sides mix the same kit differently. Against another team it works. If the team plays itself with that kit on both sides, both wear the home mix. Use a different kit slot for one of them to avoid this.
- **Team selection screens:** until the match starts, FIFA's kit previews on the team selection screen may still show the original kits. The amber note under the card header is a reminder of this.
- **Removing everything** takes two saves to give you back the original file. The first save leaves a short cleanup block that undoes what earlier saves left in the running game. The next save of that team removes it.
- Your own lines in the team file are kept. If the file also swaps a kit outside the Team Kits block, the status line says so. The Team Kits block runs last and wins.

### In-game: F12 Team Kits editor

The overlay's **Kits** tab now starts on a **Team Kits / Custom Kits** chooser and remembers the last one used. **Custom Kits** is the previous flow (side → kit type → kit set, see [Kit Sets](Kit-Sets)).

**Team Kits** is a PES-style editor split in two halves: the home team on the left and the away team on the right. Each half shows the team's crest and name, the kit drawn large with the forced goalkeeper small in the corner, and six rows:

| Row | What it does |
|---|---|
| **Combination** | Original kits, one of the saved combinations, or **+ New combination**. Saved at once. |
| **Kit** | The kit slot you are looking at (view only). It follows the combination, so one that only mixes kit 3 shows kit 3. |
| **Shirt / Shorts / Socks** | Which kit each garment comes from. Amber = not saved yet. |
| **Goalkeeper** | Automatic or a forced keeper kit for this side. |

Controls:

- **Up / Down**: choose a row.
- **Left / Right** (keys, D-pad or left stick): change it, or click the **‹ ›** arrows.
- **A / Enter** or the side's **Save** button: save the garments. Saving on the original kits or on **+ New combination** creates a new combination for that side.
- **B / Esc**: back to the chooser. LB / RB still switch tabs.

Shortcuts:

- **Hold F12 for 0.6 s**: opens the menu straight on Kits > Team Kits, or moves an open menu there. A short press of F12 still opens and closes the menu.
- **Hold gamepad Select (Back/View) for 0.6 s**: the same, from a controller.

The editor needs a match: pick both teams in FIFA first. Saves go to the same `team_<id>.lua` as the Team tab, so the main window stays in sync. As in the tab, changes apply from the next match, and FIFA's kit menu may still show the old kits.

Drawings are made in the background, so a garment swaps instantly. All kits of both teams are drawn in advance; in overlay performance mode only the visible ones are drawn.

<img src="images/kit-mixer-team-overlay.png" alt="kit-mixer-team-overaly" width="100%">

### In-game: F11 "Team combination" mode

**F11** now cycles five steps: Home → Away → Keeper → Third → **Team combination**. In Team combination mode:

- **F7 / F8** step the home team's combination (original kits plus the saved ones).
- **F9 / F10** step the away team's combination.

Each press is saved at once to `team_<id>.lua`, and the carousel draws the previous, current and next combination with the kit it actually mixes. If the team has no saved combinations, or the Revolution Mod V1.3.5 Lua is missing, the carousel shows a message and nothing is written. Picking a kit type in a Kits subtab, or pressing F11 again, leaves this mode.

<img src="images/kit-mixer-team-combination-overlay.png" alt="kit-mixer-team-combination-overaly" width="100%">

### In-game menu: Kits tab

The [in-game CGFS16 menu](In-Game-Menu) (v1.8.0, **R3 on the match hub**) has a **Kits** tab with one row for the home team and one for the away team. Each row lists the team's **Original kits** plus the combinations saved here, each with its drawing. Pick one per side and leave with **BACK**: both sides are saved to the team's `team_<id>.lua`, and this tab refreshes.

- Changes made here, in the F12 editor or with the F7–F10 hotkeys show up in the menu.
- A side is not saved if that team's combinations changed in the app while the menu was open, so a deleted combination never shifts your pick onto another one.
- It needs the same Revolution Mod V1.3.5 `player.lua`. Without a match, or without saved combinations, the tab says so.
- The menu only picks combinations. Creating or editing them, the forced goalkeeper and Custom kits stay in this tab and the F12 overlay. As everywhere else, the kits apply when the match loads.

### Changing the keys

The Team Kits shortcut (F12 or Select held) and the F7–F11 kit hotkeys can be rebound in **Settings > Controls**. See [Custom Controls](Controls).

Video tutorial (by dinei):

<a href="https://youtu.be/nuqhXdQwcqw">
  <img src="https://img.youtube.com/vi/nuqhXdQwcqw/maxresdefault.jpg" alt="Chants Audio video (click to watch on YouTube)" width="100%">
</a>

### See also

- [Kits overview](Kits): Team vs. Custom Simple vs. Custom Advanced
- [Kit Sets & hotkeys](Kit-Sets): the **Custom Simple** subtab and the F7–F11 hotkeys for kit sets
- [Kit Mixer packages](Kit-Mixer): the **Custom Advanced** subtab
- [Custom Controls](Controls): rebinding the overlay and kit keys
- [In-game CGFS16 menu](In-Game-Menu): picking combinations from FIFA's own screens (R3)
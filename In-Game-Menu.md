## In-Game CGFS16 Menu

Since v1.8.0, Server 16 has a menu **inside FIFA 16's own interface**. It looks like FIFA's Game Settings screen: tabs, rows with `< value >`, and a picture or video preview at the top right. From it you can assign stadiums, scoreboards, TV logos and movies, and pick each side's Team Kits combination, without leaving the game or opening the F12 overlay.

> The in-game menu and the [F12 overlay](Features-Overview#in-game-interactive-overlay) are two separate things. The overlay is drawn on top of FIFA by Server 16. The in-game menu is part of FIFA's own screens and works with any controller FIFA reads. You can use both.

### Installing it

The menu is installed from the **Set Up** tab, in the **In-game menu** section:

1. **Close FIFA 16.** The menu can only be installed or removed with the game closed.
2. Tick **CGFS16 menu inside FIFA 16 (R3 on the match hub)**.
3. Click **Run Setup**. The same steps install it the first time and update it to a newer version.

The status next to the item shows:

| Status | Meaning |
|---|---|
| **Installed** | The menu is installed and up to date. |
| **Update available** | This version of Server 16 ships a newer menu. Run Setup again to update it. |
| **Not installed** | The menu is not in this FIFA install. |
| **Installed, no R3** | The menu's screens are installed, but the match hub file is one the menu can't hook into, so R3 doesn't open it. |

**Uninstall in-game menu** removes it and puts back every game file it changed.

### Opening and using it

1. Start a match the usual way, until you reach the **pre-match match hub** (the Kick Off screen, and the same hub in Career, Tournaments and FUT).
2. Press **R3** (click the right stick).
3. Use FIFA's own controls: LB / RB change tabs, Up / Down pick a row, Left / Right change a value, A opens or confirms.
4. Leave with **BACK**. Server 16 saves your choices to `FSW/settings.ini` and applies them, just as if you had used the app or the F12 overlay.

The menu's texts come in FIFA 16's 16 languages and follow the language the game is using.

Choices you saved in the menu but that Server 16 has not processed yet stay selected when you reopen it.

### Tabs

#### Stadium

- **Assign to:** what the stadium applies to: **Home Team**, **Round** or **Tournament**.
- **+ Add stadium:** adds a stadium to that assignment.
- One row per assigned stadium, with its preview picture and its assets in the description. Press A on a stadium (or on **+ Add stadium**) to edit its **police, pitch pattern, net colour, goalpost model and texture, net mesh and entrance camera**, the same values as the F12 stadium wizard. **Save** keeps the changes, **Remove** takes the stadium out of the assignment, and BACK discards them.
- **Match stadium:** keeps one of the assigned stadiums for **every** match of that assignment, even after a restart, instead of the random choice or the [stadium picker](Manual-Stadium-Picker#manual-stadium-picker--multi-stadium-assignments). Set it back to **Picker/Random** to go back to the usual behaviour.

#### Scoreboard and TV Logo

Assign a pack to the **Home Team**, a **Derby** (this fixture, see [Derby Assignments](Derby-Assignments)), **Default / Friendly**, the **Round** or the **Tournament**. Each pack shows its thumbnail. **Default (FIFA 16)** removes the assignment.

See [Scoreboard packs](Scoreboards) and [TV Logo packs](TV-Logos).

#### Movies

Assign a movie pack to the **Home Team**, a **Derby**, the **Round** or the **Tournament**. The pack's intro plays muted as the preview. See [Movie packs](Movies).

#### Kits

One row for the home team and one for the away team. Each lists the team's original kits plus the combinations saved in **Kits > Team**, each with its drawing. BACK saves both sides to the team's `team_<id>.lua`, and the Kits > Team tab in the app refreshes.

- Changes you make in the app, the F12 overlay or with the F7–F10 hotkeys show up in the menu.
- A side is not saved if that team's combinations changed in the app while the menu was open, so a deleted combination never shifts your pick onto another one.
- Requires the Revolution Mod V1.3.5 `player.lua`, like Kits > Team. Without a match, or without saved combinations, the tab says so.
- Creating or editing combinations, the forced goalkeeper and Custom kits stay in the app and the F12 overlay. As in F12, the kits apply when the match loads.

See [Team Kits](Kit-Team#in-game-menu-kits-tab).

### FIFA themes

A FIFA theme (for example FIP's theme switcher) ships its own match hub and navigation files. In earlier builds this removed R3. Now:

- Any match hub is hooked when the menu is installed, including a theme's own.
- A theme's match hub is kept as the original, so uninstalling the menu puts the theme's file back.
- Server 16 checks the install **when it starts** and **before Launch FIFA 16**, and repairs it if a theme changed it (FIFA must be closed for the repair).

If R3 still doesn't open the menu after changing a theme, close FIFA and click **Run Setup** again.

### Troubleshooting

- **R3 does nothing:** check the status in the Set Up tab. **Not installed** or **Update available**: run Setup with FIFA closed. **Installed, no R3**: the match hub is one the menu doesn't recognise. Changed theme: see [FIFA themes](#fifa-themes).
- **Install or uninstall refused:** FIFA 16 is still running. Close it first.
- **A choice didn't apply:** you must leave the menu with **BACK**. Check `runtime/server16.log` for the lines that start with `In-game menu:`.

### Where the files go

- The menu's own files are installed into FIFA's `data/ui` folder. Install state and backups of the game files it changes are kept in `<FIFA 16>/_cgfs16_ingame/`.
- The data Server 16 shows in the menu (lists, preview pictures, movies) is written to `data/ui/cgfs16/`.
- **Match stadium** choices are stored in `FSW/settings.ini`, section `[ForcedStadium]`, as `<section>_<key>=<stadium>` (for example `stadium_241=...` for a home team, or `comp_12=...` for a round or tournament).

### See also

- [Features overview: In-game overlay](Features-Overview#in-game-interactive-overlay): the F12 overlay
- [Manual Stadium Picker & Multi-Stadium Assignments](Manual-Stadium-Picker)
- [Team Kits](Kit-Team)
- [Scoreboards](Scoreboards) · [TV logos](TV-Logos) · [Movies](Movies) · [Derby assignments](Derby-Assignments)

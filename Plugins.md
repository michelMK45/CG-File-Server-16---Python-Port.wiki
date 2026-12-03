## Plugins Tab (FIFA Plugin Loader)

The **Plugins** tab (between **Set Up** and **Settings**) manages the `.asi` plugins of the third-party **FIFA Plugin Loader**, a `winmm.dll` placed next to `fifa16.exe` that loads everything in the game's `plugins\` folder when FIFA starts. The loader is not part of Server 16: **Download Plugin Loader** opens its [forum thread](https://soccergaming.com/forums/threads/fifa-16-plugin-loader.6475276/), and the tab says so when it isn't installed. The FIFA folder has to be set first (Set Up tab).

### What the tab does

- **Open plugins folder** opens `<FIFA 16>\plugins\`, creating it if it is missing.
- There is one row per `.asi` file, with:

| Control | What it does |
|---|---|
| **ON** / **OFF** | Turns the plugin on or off by renaming it between `name.asi` and `name.asi.disabled`. |
| **⚙** | Opens the plugin's settings file (`name.ini`, looked for in `plugins\` and then in the FIFA folder). Greyed out if it has none. |
| **✔** / **✖** | While FIFA runs: whether the game actually loaded the plugin. ✖ means it is ON but wasn't loaded. |
| Name | Hover to see the file name. |

- The icons appear a few seconds after FIFA starts. No icon is shown while FIFA is closed, for a plugin that is OFF and not loaded, or for a failed plugin you switched during the current FIFA session.
- If both `name.asi` and `name.asi.disabled` exist, the ON/OFF button is locked until you delete one of them.

⚠ **Turning a plugin OFF does not undo what it installed** (database tables, assets): it only stops it from loading. Changes apply the next time FIFA starts.

### The settings editor

- The **Settings** view shows one field per `key = value` line, grouped by section, with the file's own comments as notes next to the settings they describe.
- The **Text** view shows the raw file, for what the form can't do, such as adding a key or re-enabling a commented-out line. Very large files open here.
- Saving changes only what you edited and keeps the previous file as `name.ini.cgfs16.bak`. If another program changed the file while the window was open, you are asked whether to reload it or overwrite it.
- Some plugins only read their ini when FIFA starts.

### FIFA crashes or hangs at every start: `d3d11.dll`

Some graphics mods ship a second ASI loader named `d3d11.dll`. Next to the Plugin Loader's `winmm.dll`, it makes FIFA crash or hang every time it starts. **Rename it to `d3d11.dll.disabled` (or delete it)** in the FIFA folder; the mod's `.asi` plugins keep loading from `plugins\` through `winmm.dll`.

The Plugins tab shows a red warning with the file's path when it finds this. It warns about any `d3d11.dll` next to the Plugin Loader, and never renames anything by itself.

### Other troubleshooting

- **A plugin shows ✖:** the loader fails silently by default. Set `DEBUG_MODE=1` under `[LOADER]` in `plugins\loader.ini` to get a message box for each plugin, including the ones that fail to load. The boxes pause FIFA's start, so set it back to `0` afterwards.
- The loader only reads files directly inside `plugins\`, not subfolders.
- **The loader disappeared after installing Expanded World Career Mode:** its installer deletes `winmm.dll` on every install and update. A copy of the removed file is kept in `world_career_original_backup\files\winmm.dll`. Using the Plugin Loader together with that mod has not been tested.

### Plugin shipped with Server 16

[`SERVER16_Ropes.asi`](Stadium-Net-Values#goal-net-ropes) hides the goal-net ropes per stadium. It is installed from the Set Up tab and listed here like any other plugin.

## Stadium Net Values

The goal net is tuned per stadium with one comma-separated line. Edit it in the Settings Editor: **Net By Stadium Name** for custom stadiums (`[stadiumnetname]`) or **Net By Stadium ID** for vanilla ones (`[stadiumnetid]`). These values need the **Stadium Net** module on (Dashboard → Modules → Stadium).

```text
down,high,rig,shape,tension,ropes,nettension
```

| # | Value | Editor control | Options | Default |
|---|---|---|---|---|
| 1 | Down Deep | **Down Deep** | free number | `1089199011` |
| 2 | High Deep | **High Deep** | free number | `1087199011` |
| 3 | Rig (number of supports) | **Rig** | 0–10 | `2` |
| 4 | Shape | **Shape** | `square(0)` / `triangle(1)` | `square(0)` |
| 5 | Classic tension | **Tension (classic)** | 0 / 1 / 2 | `0` |
| 6 | Rope level | **Ropes** | 0–3, see [Goal-net ropes](#goal-net-ropes) | none |
| 7 | Net tension | **Net tension (all)** | 0–3, see [Net tension (all)](#net-tension-all) | `0` |

- The first five values are written into FIFA's memory when the match's TV bumper loads.
- **Shape** is a net-physics flag, not a goalpost-frame selector: it does not swap the goal's mesh. Rectangular vs. triangular frames come from the goalpost assets — the stadium's `GoalpostGBD/` folder or a [Goalpost Model pack](Goalposts#goalpost-model--texture-packs). To change the net's hole pattern (square, hexagonal, small or large holes), use a [Net Mesh pack](Net-Mesh#net-mesh-packs), which is independent of these values.
- Fields 6 and 7 are optional. An entry with **Ropes** at `0` and **Net tension (all)** at `0` is saved as the classic five values.
- Entries with only four or five values are valid. When editing by hand, don't leave a field blank, as it shifts the saved list.

### Tension (classic)

It only has a visible effect when **Down Deep** is `1089438971` or `1093138971`; other depths silently ignore it. It also needs a game build whose `attribdb.bin` provides loose/normal/tense `soccernet` presets (not shipped with CGFS16), and the stadium's `soccernet` lines disabled in its `rna.ini`/`cl.ini` — which in turn breaks supports beyond 4. Leave it at `0` if you don't have that setup.

For a tension setting that works on any net depth, use **Net tension (all)** instead. Its `cl.ini` requirement is different, so use one or the other.

### Net tension (all)

Before the match, Server 16 rewrites the goal-net presets FIFA keeps in memory, so it works on every net depth.

| Level | Effect |
|---|---|
| `0 - Game default` | Nothing is changed. If an earlier match in the same FIFA session changed the presets, the original values are put back. |
| `1 - Loose` | Loose net. |
| `2 - Normal` | Normal tension. |
| `3 - Tense` | Tight net. |

**Required:** `cl.ini` or `rna.ini` in the FIFA folder must have this net line, and it should be the only active (uncommented) net line:

```ini
SOCCERNET_BOX_NORMAL_NORMAL_4_SUPPORTS=1
```

While the line is missing, the net editor shows a warning with an **Add to cl.ini** button. It appends the line to `cl.ini` (creating the file if needed, and keeping the original as `cl.ini.cgfs16.bak`). It does not comment out other net lines you may have. **Restart FIFA** afterwards, since it reads the file at start-up.

- The number of supports is taken from **Rig**; stadiums with 2 supports use their own set of presets.
- The values are written while the match is being prepared. If it seems to have no effect, look for the `Net physics:` lines in `runtime/server16.log`.
- Turning the **Stadium Net** module off does not undo values already written in the running FIFA session.

#### Custom presets: `FSW/net_physics.json`

Optional. It replaces the built-in values. Use `"all"` for the general presets and a number (such as `"2"`) for stadiums with that many supports. Anything you leave out keeps its default.

```json
{
  "all": {
    "loose":  { "mass": 0.002, "tension": -0.06,  "weighting": 10 },
    "normal": { "mass": 0.001, "tension": -0.001, "weighting": 10 },
    "tense":  { "mass": 0.002, "tension": 0.08,   "weighting": 5 }
  },
  "2": {
    "loose":  { "mass": 0.002, "tension": 0.05, "weighting": 1.9 },
    "normal": { "mass": 0.001, "tension": 0.06, "weighting": 5.7 },
    "tense":  { "mass": 0.002, "tension": 0.10, "weighting": 11 }
  }
}
```

`support_tension` and `seam_relaxation` can also be set in any preset.

### Goal-net ropes

A stadium can hide some or all of the **ropes that hold the goal net up**. This is done at render time by the `SERVER16_Ropes.asi` plugin; without the plugin, the **Ropes** field does nothing.

The levels are `0 - All ropes`, `1 - Hide the centre ropes`, `2 - Hide centre and top ropes` and `3 - Hide all ropes`.

#### Install

1. Install the [FIFA Plugin Loader](Plugins) (`winmm.dll`).
2. Close FIFA. In **Set Up → Installer**, tick **SERVER16_Ropes.asi** in the **Goal-net ropes plugin** section (unticked by default). **Untick `FSW/settings.ini` if you have your own assignments**, then press **Run Setup**.
3. Set the **Ropes** level in the stadium's net entry.

The Set Up row shows the plugin's state (installed, older version, switched off, not installed, or loader not installed), and the net editor shows a warning while the plugin can't work. After updating Server 16, run that Setup item again if it reports an older version. The plugin can be switched off in the [Plugins tab](Plugins).

#### Default level for other stadiums

`plugins\SERVER16_Ropes.ini` is created the first time FIFA starts with the plugin. Its `Level=` (default `0`) applies whenever Server 16 sets no rope level: the stadium has no net entry or only five values, the **Stadium Net** module is off, or the round is excluded. It is re-read every second, so you can change it during a match.

⚠ Because an entry with **Ropes** `0` and **Net tension (all)** `0` is saved with five values, such a stadium also follows the ini's `Level=`. This only matters if you change that value from `0`.

The plugin writes `plugins\SERVER16_Ropes.log` (turn it off with `Log=0`). Leave the hash settings in the ini as they are.

## Features

### Live Match-Aware Asset Switching

The app attaches to FIFA 16's memory to read the current match context — home team, competition, round — and automatically applies whichever stadium, scoreboard, TV logo, movie, and chants you've assigned to that match. Assignments can be set by home team, round, tournament, or a default fallback — and, for scoreboards, TV logos and movies, by one specific fixture (a [derby](Derby-Assignments#derby-assignments)) — so there's no manual file-swapping before each match.

### In-Game Interactive Overlay

A fullscreen overlay renders directly on top of FIFA 16 — even in exclusive fullscreen — so you can assign assets without ever leaving the game. The menu is rendered by **RmlUi**:

- Open with **F12**, or hold **Start / Menu** on a gamepad for 0.6 seconds; press F12 again (or use the controller) to close it. Holding **F12** or gamepad **Select** for 0.6 seconds opens it straight on Kits > Team Kits. All these shortcuts can be rebound in **Settings > Controls** — see [Custom Controls](Controls).
- Fully navigable with keyboard, controller, **or mouse** — click tabs, rows, and the scrollbar directly, with a tab indicator that glides smoothly between selections.
- The panel can be **dragged and resized** like a real window, and remembers its position/size across close/reopen.
- Live preview images/video for stadiums, scoreboards, TV logos, and movies, shown inline as you browse.
- A live **scoreboard widget** (both crests, score, match clock) on the dashboard.
- A **country filter panel** on the Stadiums tab (gamepad Y, or a mouse "Filter" button) with multi-select by country code and an A-Z/Z-A sort toggle.
- A manual **in-game stadium picker** when random stadium selection is turned off — see [Manual Stadium Picker & Multi-Stadium Assignments](Manual-Stadium-Picker#manual-stadium-picker--multi-stadium-assignments).
- The Stadiums tab's assign wizard also covers **Goalpost Model**, **Goalpost Texture** and **Net Mesh** (after Police/Pitch/Net), with previews — see [Goalpost Model & Texture Packs](Goalposts#goalpost-model--texture-packs) and [Net Mesh Packs](Net-Mesh#net-mesh-packs).
- A **Kits** tab with two modes: **Team Kits**, a PES-style home/away editor for each team's kit combinations — see [Team Kits](Kit-Team#in-game-f12-team-kits-editor) — and **Custom Kits**, to pick Kit Sets. Kit Sets and Team combinations can also be cycled with F7–F11 without opening the menu — see [Kit Sets](Kit-Sets#kit-sets).
- Shows the active assignment mode (Round, Tournament, Derby, Home Team, or Default) for each asset type.
- Prefer FIFA's own menus? Most of these assignments can also be made from the [in-game CGFS16 menu](In-Game-Menu) (R3 on the match hub).
- The Scoreboards, TV Logos and Movies tabs offer a **Derby** scope next to Home Team / Round / Tournament, to assign a pack to the fixture being played — see [Derby Assignments](Derby-Assignments#derby-assignments).
- Can be disabled entirely from the settings panel if you only want the desktop window; an overlay performance mode is also available for lower-end setups, which skips thumbnail/preview rendering in the overlay.

⚠ **Known limitation:** a mouse click can still also reach FIFA's own menu underneath while the overlay is open, since FIFA reads mouse input through exclusive DirectInput rather than window messages. Mouse works fine for navigating the CGFS menu itself — just be mindful of where you click on screen while it's open.

#### Inject overlay into FIFA

**Settings > Overlay Settings** has an **Inject overlay into FIFA** switch, on by default. **If FIFA closes a few seconds after starting, turn it off:** Server 16 then never loads its overlay into the game.

Without the overlay there is no F12 menu, no in-game or stadium loading notices and no kit carousel, and the stadium is picked at random instead of with the [picker](Manual-Stadium-Picker). Everything else keeps working, including the [in-game CGFS16 menu](In-Game-Menu), which is part of FIFA's own screens. If FIFA is already running when you turn it off, the overlay disappears at once but stays loaded until FIFA closes.

The other overlay switches only mean something while the overlay is injected, so they are greyed out while this one is off. The **Show notifications** toggle sits next to **Enable in-game overlay**.

### In-Game CGFS16 Menu (R3)

There is also a Server 16 menu built into **FIFA 16's own interface**, styled like FIFA's Game Settings screen. Press **R3 on the pre-match match hub** to assign stadiums (with their police, pitch, net, goalposts, net mesh and entrance camera), scoreboards, TV logos, movies and each side's Team Kits combination, then leave with BACK and Server 16 saves and applies your choices. Its **Match stadium** row keeps one stadium for every match of an assignment. It is installed and updated from the Set Up tab, repairs itself after a FIFA theme switch, and comes in FIFA's 16 languages. See [In-Game CGFS16 Menu](In-Game-Menu#in-game-cgfs16-menu).

### Stadium Management

- Assign stadiums per home team, round, or full tournament, plus randomized multi-stadium rotations — or turn randomization off and pick manually in-game; see [Manual Stadium Picker & Multi-Stadium Assignments](Manual-Stadium-Picker#manual-stadium-picker--multi-stadium-assignments).
- A team/round/tournament can hold more than one stadium at once, each with its own independently-editable Police/Pitch/Net/Goalpost values.
- Load stadiums from a plain folder or from `.zip` / `.rar` archives — archives are extracted on the fly to a temp folder and cleaned up automatically afterward.
- Optional preview images shown on the dashboard, the Assign Stadium window, and the loading modal.
- Per-stadium gameplay camera overrides so the Broadcast camera's height/position can be tuned to each stadium's own geometry.
- Per-stadium goalpost **model** and **texture/color** packs — two independent, freely mixable packs instead of one bundled folder — plus crowd-chair replacement (`NoSeats.rx3`) and stadium-specific movies/bumpers. See [Goalpost Model & Texture Packs](Goalposts#goalpost-model--texture-packs).
- Shared **Entrance Camera** packs: assign one exterior camera to as many stadiums as you like, instead of copying it into each stadium's `EntranceScene/` — see [Entrance Camera Packs](Entrance-Camera-Packs#entrance-camera-packs).
- Per-stadium **net values** (depth, rig, shape and tension) — see [Stadium Net Values](Stadium-Net-Values#stadium-net-values).
- Per-stadium **net tension** that works on any net depth, and hiding of the **goal-net ropes** through a bundled plugin — see [Net tension (all)](Stadium-Net-Values#net-tension-all) and [Goal-net ropes](Stadium-Net-Values#goal-net-ropes).
- Per-stadium **Net Mesh** packs that change the goal net's hole pattern, independently of the goalposts — see [Net Mesh Packs](Net-Mesh#net-mesh-packs).
- Custom pre-match stadium display names (`scoreboardstdname`) are rendered on FIFA's presentation screen — see [Custom Stadium Display Name](Stadium-Display-Name#custom-stadium-display-name).
- Each of these can be switched on or off individually from the Dashboard's grouped Modules card — see [Dashboard Modules](Dashboard-Modules#dashboard-modules).

### Camera Packages

Supports Anth's FIFA 16 AIO Camera Mod Package out of the box. Presets are auto-discovered with their own preview images, applied with one click, and `REGENERATOR.exe` is launched automatically afterward if it's present next to your FIFA install.

### Kit Mixer

Build a custom kit per team and kit type (home / away / keeper / third) without hand-editing `.rx3` files. Three subtabs cover three different workflows (see the [Kits overview](Kits)):

- **Team** — mix shirt, shorts and socks from the team's own kits, in several named combinations per team, with a Home/Away choice and a forced goalkeeper per side. No `.rx3` is touched; it needs the Revolution Mod V1.3.5 Lua. Also editable in-game from the F12 overlay. See [Team Kits](Kit-Team#team-kits).
- **Custom Advanced** — mix a jersey texture from one kit source with the shorts/socks from a different source, applied live; swap kit numbers and the kit-selection UI thumbnail independently of the jersey texture; pick a jersey name text color, including ready-made swatches parsed from any Lua bundled with the kit source; selectively restore exactly what you changed — texture, numbers, thumbnail, or name color — for one team + kit type, without touching the rest.
- **Custom Simple (Kit Sets)** — pick a ready-made kit set (jersey + numbers + thumbnail together) and apply it in one action, with an optional linked goalkeeper kit per tournament; cycle through kit sets in-game with **F7–F11** without opening the menu at all. See [Kit Sets](Kit-Sets#kit-sets).
- **3D kit drawings**: the kit pictures in every subtab, the F12 Team Kits editor and the in-game menu are rendered from FIFA 16's own shirt, shorts and sock models with the kit's textures, with the right collar for each shirt. See the [Kits overview](Kits#kit-drawings).
- Kit-selection UI thumbnails can be baked directly from a loose `.png`/`.jpg` image instead of needing a hand-prepared `.dds` file.
- Browsable **Team Picker** dialogs with crest previews and search replace plain dropdowns in the "Pick Team" flow.

### Asset Modules: Ball, Referee, Wipe, Adboard

Four additional per-round asset assignments, editable from the Settings Editor's **Match Assets** tab (with a texture preview of each pack): match **Ball**, **Referee** kits, **Wipe** transition animations, and **Adboard** pitch-side advertising. Each has its own switch in the Dashboard's Modules card. See [Ball, Referee, Wipe & Adboard Folders](Match-Asset-Packs) for folder layout.

### Assets Extractor

Unpacks vanilla FIFA game content (database, kit textures/numbers/thumbnails, team crests, league logos) into loose files, which is what lets Kit Mixer changes apply without restarting FIFA. Recommended for vanilla installs only — extracting over a total-conversion mod can overwrite and corrupt its custom content.

### Custom Substitutions

Raise FIFA 16's hardcoded 3-substitution-per-match limit. With the **dinput8 L9** mod installed, Server 16 saves the substitutions (1–12) and the bench size (7–12) in its `dinput8_L9.ini`, applied the next time FIFA starts. Otherwise its own hook allows 1–9 (1–5 have been validated in live testing): the app arms the change automatically at the right point in the match and applies it for both teams, with real-time status messages and an optional "auto-apply every match" toggle. See [Custom Substitutions](Substitutions#custom-substitutions-details).

### Plugins Tab

A **Plugins** tab manages the third-party FIFA Plugin Loader's `.asi` plugins: switch them on or off, edit their ini files, and see whether FIFA actually loaded each one. See [Plugins Tab](Plugins#plugins-tab-fifa-plugin-loader).

### Gamepads Bridge

A dedicated **Gamepads** tab that translates up to 4 physical controllers (non-Xbox pads) into virtual Xbox 360 pads, since FIFA 16 only reliably reads XInput/Xbox-layout input. It's app-level, not tied to FIFA being open — see [Gamepads Bridge Details](Gamepads#gamepads-bridge-details).

### Chants & Audio

Assign per-team/tournament chants and anthems under `FSW/Chants`, played back through the app's own audio engine during matches, including held goal-song playback that doesn't overlap the regular chants loop, plus an optional per-team entrance anthem (`Entrance.mp3`) played during the pre-kickoff walkout, which a tournament or a single round can override with its own. A folder can hold several numbered goal songs and entrance anthems (`ClubSong2.mp3`, `Entrance2.mp3`…), picked at random — see [Chants Audio Files](Chants-Audio#chants-audio-files) below.

### Discord Rich Presence

Optionally shows your current match, teams, and stadium in your Discord status via local IPC — fully optional, and entirely local/private (no data leaves your machine except to your own Discord client). If you want stadium preview images in your status, the **ImgBB API Key** button in Settings sets the uploader's key without editing `settings.json` (applied immediately, no restart). See [DISCORD_SETUP.md](https://github.com/michelMK45/CG-File-Server-16---Python-Port/blob/main/DISCORD_SETUP.md) for setup.

### Assignment & Settings Editors

Built-in editors read and write `FSW/settings.ini` directly from the UI: stadium/scoreboard/TV logo/movie/ball/referee/wipe/adboard assignments, excluded competitions or rounds, stadium net values (including tension and ropes), per-stadium goalpost, net mesh and entrance-camera packs, scoreboard display names, and chants entries — changes apply back into the running app immediately where possible.

Movie assignment (the quick "Assign Movie" dialog and the larger version in the Settings Editor's Movies/TeamMovies/DerbyMatch tabs) shows a small embedded video preview, audio included — pick a movie and it autoplays right there before you assign it (an Autoplay toggle can turn that off), with a volume slider and a fullscreen button. This decodes through `ffpyplayer` (bundled FFmpeg + SDL2, see [Requirements](Developers#requirements)) — no separate player install needed; if that package is missing from the build, the preview controls are simply disabled with an explanatory note, everything else keeps working normally.

Live previews cover every asset type across the Settings Editor and the assignment dialogs — thumbnail images for stadiums/scoreboards/TV logos/pitch/net/police, per-track play/stop for chants — instead of just a filename, plus a **"Reveal in Explorer"** button that opens the currently selected asset's folder or archive directly. A dedicated **Settings** tab groups App Settings and Overlay Settings separately from the Dashboard's Modules card, and a magnifying-glass **UI zoom control** scales fonts and window/dialog sizing app-wide.

Bindings can also be shared between installs — see [Settings Export & Import](Settings-Export-Import#settings-export--import).

## Feature Guide Index

New here? Start with [Getting Started](Getting-Started#getting-started) to install the app, then use this table to jump straight to the setup guide for whichever feature you want to use — grouped by asset type, each row links to the exact section explaining the required folder layout, ini settings, or in-game controls.

| Category | Feature | What it's for | Setup guide |
|---|---|---|---|
| Start here | New to the app / fastest path to a working setup | A short, ordered checklist covering install → assign → play | [Quick Guide](Quick-Guide#quick-guide) |
| Start here | First install / pointing the app at FIFA 16 | Getting the app running for the first time | [Getting Started](Getting-Started#getting-started) |
| Start here | Coming from the original CGFS16 (`Server16.exe`) | Keeping your existing folders and `settings.ini` assignments when switching to the Python port | [Migrating From The Original CGFS16](Migrating-from-CGFS16#migrating-from-the-original-cgfs16) |
| Start here | Antivirus flags the app or breaks FIFA | Understanding and fixing the false-positive detection | [Antivirus / Windows Defender Warnings](Antivirus#antivirus--windows-defender-warnings) |
| Start here | FIFA crashes or hangs at every start with the Plugin Loader installed | The `d3d11.dll` conflict and how to fix it | [Plugins: `d3d11.dll`](Plugins#fifa-crashes-or-hangs-at-every-start-d3d11dll) |
| Overlay | The in-game F12 overlay menu | Opening/closing it, navigation, mouse support, known limitations | [In-Game Interactive Overlay](Features-Overview#in-game-interactive-overlay) |
| Overlay | FIFA closes a few seconds after starting | The **Inject overlay into FIFA** switch in Settings > Overlay Settings, and what you lose with it off | [Inject overlay into FIFA](Features-Overview#inject-overlay-into-fifa) |
| In-game menu | Assigning stadiums, scoreboards, TV logos, movies and Team Kits from FIFA's own screens (R3 on the match hub) | Installing it from the Set Up tab, its tabs, FIFA themes | [In-Game CGFS16 Menu](In-Game-Menu#in-game-cgfs16-menu) |
| In-game menu | Always using the same stadium for a team, round or tournament | **Match stadium** row and the `[ForcedStadium]` section | [In-game menu: Stadium tab](In-Game-Menu#stadium) |
| Stadium | Loading stadium packs (folders/`.zip`/`.rar`) | Expected stadium folder contents and archive support | [Stadium Folder And Archive Loading](Stadium-Loading#stadium-folder-and-archive-loading) |
| Stadium | Stadium preview thumbnails | Where to place preview images so they show up in the app/overlay | [Stadium Preview Images](Stadium-Previews#stadium-preview-images) |
| Stadium | Assigning more than one stadium to a team, or picking manually in-game | Multi-stadium assignments and the manual in-game picker | [Manual Stadium Picker & Multi-Stadium Assignments](Manual-Stadium-Picker#manual-stadium-picker--multi-stadium-assignments) |
| Stadium | Swapping a stadium's goalposts/net color | Model + texture pack folder layout | [Goalpost Model & Texture Packs](Goalposts#goalpost-model--texture-packs) |
| Stadium | Custom stadium name on the pre-match screen | Setting up the `scoreboardstdname` override | [Custom Stadium Display Name](Stadium-Display-Name#custom-stadium-display-name) |
| Stadium | Per-stadium Broadcast camera tuning | `bcgameplay_176/261.dat` setup | [Gameplay Camera Files](Gameplay-Cameras#gameplay-camera-files) |
| Stadium | Reusing one entrance/exterior camera across stadiums | Shared `FSW/Camera/EntranceScene` packs and their priority over the stadium's own camera | [Entrance Camera Packs](Entrance-Camera-Packs#entrance-camera-packs) |
| Stadium | Goal net depth, rig, shape and tension | The net values, where they're edited, and the classic Tension caveat | [Stadium Net Values](Stadium-Net-Values#stadium-net-values) |
| Stadium | A looser or tighter goal net on any net depth | **Net tension (all)**, the required `cl.ini` line and custom presets | [Net tension (all)](Stadium-Net-Values#net-tension-all) |
| Stadium | Hiding the ropes that hold the goal net up | Installing `SERVER16_Ropes.asi` and setting a level per stadium | [Goal-net ropes](Stadium-Net-Values#goal-net-ropes) |
| Stadium | Changing the goal net's hole pattern (square, hexagonal, small/large) | `FSW/NetMesh` pack layout, where to assign it, and the Net Mesh module | [Net Mesh Packs](Net-Mesh#net-mesh-packs) |
| Scoreboard / TV Logo / Movie | Scoreboard packs | `ScoreBoardGBD` folder layout and round/tournament/derby/home-team assignment | [Scoreboard packs](Scoreboards) |
| Scoreboard / TV Logo / Movie | Pack crests or fonts staying in FIFA's menus after the match | How crests are restored, and the optional `FSW/ScoreBoardDefaults/` folder | [Scoreboard crests restored after the match](Scoreboards#scoreboard-crests-restored-after-the-match) |
| Scoreboard / TV Logo / Movie | TV Logo packs | `TVLogoGBD` folder layout and assignment | [TV Logo packs](TV-Logos) |
| Scoreboard / TV Logo / Movie | Movie packs (intro movie / competition bumper) | `MoviesGBD` folder layout, assignment, and video preview | [Movie packs](Movies) |
| Scoreboard / TV Logo / Movie | A scoreboard, TV logo or movie for one specific fixture | Derby keys (`<home id>vs<away id>`), where to assign them, and their place in the priority order | [Derby Assignments](Derby-Assignments#derby-assignments) |
| Camera | Camera mod packages (Anth's AIO Camera Mod) | Required folder layout and how applying a preset works | [Camera Packages](Camera-Packages#camera-packages) |
| Kits | Combining a team's own kits (home shirt + away shorts, and so on) | The **Team** subtab, the F12 Team Kits editor and the F11 Team combination mode | [Team Kits](Kit-Team#team-kits) |
| Kits | Building custom kit packs for Kit Mixer | `FSW/Kits` folder structure | [Kit Mixer: Custom Advanced, package structure](Kit-Mixer#package-structure-fswkits) |
| Kits | Ready-made kit sets + F7–F11 in-game hotkeys | Kit Sets folder layout and hotkey behavior | [Kit Sets](Kit-Sets#kit-sets) |
| Overlay | Changing the F7–F12 keys or the gamepad shortcuts | **Settings > Controls**, press and hold bindings | [Custom Controls](Controls#custom-controls) |
| Chants & Audio | Team/goal chants and the pre-kickoff entrance anthem | `FSW/Chants` layout, volumes, and the Team Entrance sequence | [Chants Audio Files](Chants-Audio#chants-audio-files) · [Team Entrance](Team-Entrance#team-entrance) |
| Chants & Audio | Several goal songs or entrance anthems per team, picked at random | Numbered `ClubSong2.mp3` / `Entrance2.mp3` variants and which file names count | [Random Goal Songs & Entrance Anthems](Random-Goal-Songs#random-goal-songs--entrance-anthems) |
| Chants & Audio | An entrance anthem for a whole competition or one round | `[tournamententrance]` / `[roundentrance]` and their priority over the home team's | [Tournament / round entrance](Tournament-Round-Entrance#tournament--round-entrance) |
| Extra assets | Ball / Referee / Wipe / Adboard packs | Folder layout for each of the four extra asset modules | [Ball](Ball) · [Referee](Referee) · [Wipe](Wipe) · [Adboard](Adboard) · [shared rules](Match-Asset-Packs) |
| Gameplay | Using non-Xbox controllers in FIFA | Bridging up to 4 physical pads into virtual Xbox 360 pads, optionally hiding the raw pad from FIFA | [Gamepads Bridge](Features-Overview#gamepads-bridge) |
| Gameplay | Raising the 3-substitution match limit or the bench size | The dinput8 L9 method and Server 16's own hook | [Custom Substitutions Details](Substitutions#custom-substitutions-details) |
| Tools & Settings | Managing the FIFA Plugin Loader's `.asi` plugins | ON/OFF, the ini editor, loaded icons and troubleshooting | [Plugins Tab](Plugins#plugins-tab-fifa-plugin-loader) |
| Tools & Settings | Switching features on/off, launching FIFA automatically (Autorun) | The Dashboard's grouped Modules card and what each switch controls | [Dashboard Modules](Dashboard-Modules#dashboard-modules) |
| Tools & Settings | Unpacking vanilla game content (kits, crests, league logos, DB) | Using the Assets Extractor on a vanilla install | [Assets Extractor Details](Assets-Extractor#assets-extractor-details) |
| Tools & Settings | Copying your bindings to another install | Exporting/importing `settings.ini` sections | [Settings Export & Import](Settings-Export-Import#settings-export--import) |
| Tools & Settings | Showing your match in Discord | Setup, plus why/how to switch to your own (optional) Client ID | [Discord Rich Presence](Features-Overview#discord-rich-presence) · [Using Your Own Client ID](Discord#discord-rich-presence--using-your-own-client-id-recommended) · [DISCORD_SETUP.md](https://github.com/michelMK45/CG-File-Server-16---Python-Port/blob/main/DISCORD_SETUP.md) |
| Developers | Running from source / building the `.exe` | Developer setup, not needed just to use the app | [For Developers](Developers#for-developers) |

## Dashboard Modules

The **Modules** card on the Dashboard switches each feature on or off (stored under `[Modules]` in `FSW/settings.ini`). The switches are grouped by what they affect, and hovering over one shows what it does:

| Group | Modules |
|---|---|
| **Stadium** | Stadium, Entrance Camera, Goalposts, Net Mesh, Stadium Net |
| **UI** | TVLogo, Scoreboard, Stadium Name, Movies |
| **Sound** | Chants, Away Chants, Away Club Song, Team Entrance Anthem, Tournament Entrance Anthem |
| **Game** | Ball, Adboard, Referee, Wipe |
| **Other** | Autorun, Discord RPC |

**Entrance Camera** and **Goalposts** only control the shared packs assigned to stadiums (`FSW/Camera/EntranceScene/` and `FSW/Goalpost/`): with them off, a stadium still uses its own `EntranceScene/` and `GoalpostGBD/` folders. **Net Mesh** (v1.7.1) does the same for the goal net pattern packs in `FSW/NetMesh/`, with its own switch independent of Goalposts: with it off, the stadium's own net is used. All three are on by default, including on installs that predate them, so existing assignments keep working after an upgrade.

**Autorun** launches FIFA automatically when CGFS16 starts (the same as the **Launch FIFA** button), if a FIFA executable is linked and FIFA is not already running. It is off by default and does nothing until a FIFA executable is linked.

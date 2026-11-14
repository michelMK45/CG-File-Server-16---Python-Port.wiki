## Manual Stadium Picker & Multi-Stadium Assignments

By default, when a team/round/tournament has more than one stadium assigned, CGFS picks one at random each match ("Randomize multiple stadium selection", on by default in the Settings tab). Turn that toggle off and an in-game picker panel opens instead — a scrollable, thumbnail-backed list (capped at 64 entries) you choose from manually before the match loads.

Each stadium in a multi-stadium assignment can carry its own Police/Pitch/Net/Goalpost/Net Mesh values, edited from a two-list **Assigned / Available** UI in the Settings Editor, rather than one shared triple for the whole assignment.

<img src="images/stadium-picker.png" alt="stadium-picker" width="500">

If **Inject overlay into FIFA** is off (Settings > Overlay Settings), the picker can't be shown, so the stadium is picked at random — see [Inject overlay into FIFA](Features-Overview#inject-overlay-into-fifa).

### Always the same stadium: Match stadium

Since v1.8.0 the [in-game CGFS16 menu](In-Game-Menu#stadium)'s **Stadium** tab has a **Match stadium** row. Pick one of the assignment's stadiums there and it is used for **every** match of that assignment (home team, round or tournament), even after restarting the app, instead of the random choice or the picker. This works in random mode too. Set it back to **Picker/Random** to go back to the usual behaviour.

The choice is stored in `FSW/settings.ini`:

```ini
[ForcedStadium]
stadium_241=<stadium>
comp_12=<stadium>
```

The key is `<section>_<key>` of the assignment: `stadium_<home team id>` for a home team, `comp_<id>` for a round or tournament. It only applies while that stadium is still in the assignment's list. Removing the stadium from the list in the menu also removes the forced choice.

The same tab also adds stadiums to an assignment and edits each one's police, pitch, net, goalposts, net mesh and entrance camera, like the F12 stadium wizard.

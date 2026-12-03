## Custom Substitutions Details

The **Substitutions** control on the Matchup Live card lets you raise FIFA 16's hardcoded 3-substitution-per-match limit. It works in one of two ways, and the app picks it for you:

| Your install | Method | Substitutions | Bench |
|---|---|---|---|
| **dinput8 L9** installed | Saved in `dinput8_L9.ini` | 1–12 | 7–12 |
| No dinput8 L9, or **Use legacy features** on | Server 16's own live hook | 1–9 | unchanged |

### With dinput8 L9 (Modern Kickoff)

When the **dinput8 "Line 9"** mod (`dinput8.dll` plus `dinput8_L9.ini`) is next to `fifa16.exe`, the card shows two fields, **Substitutions** and **Subs on bench**:

1. Close FIFA. L9 reads its ini only when the game starts, so the fields are locked while FIFA runs.
2. Enter both values and press **Confirm**. Substitutions go from 1 to 12, the bench from 7 (FIFA's original) to 12, and there can't be more substitutions than players on the bench.
3. Start FIFA. L9 applies the values to **both teams** in every mode. They stay in the ini, so there is nothing to re-apply each match.

- Only the `[Wechsel]` and `[Ersatzbank]` entries are edited (`Aktiv`, `Anzahl`, `Bank`); the previous file is kept as `dinput8_L9.ini.cgfs16.bak`.
- A bench of more than 7 needs SubsOn's `data\ant.cbac` with 12 bench places; without it the bench stays at 7.
- With more than 10 on the bench, some substitutes may appear floating in the air.
- Next to the fields, the card shows what L9 reported applying at the last FIFA start (read from `dinput8_L9.log`).
- **Settings > App Settings** shows whether dinput8 L9 and Gameplay Extender are installed (with their versions) and which method is in use. Gameplay Extender is only detected, not configured.
- To keep Server 16's own method even with L9 installed, turn on **Use legacy features** there. If L9's `[Wechsel]` is also active, the card warns that both are setting the substitutions.

### Server 16 hook (legacy)

Without dinput8 L9, or with **Use legacy features** on:

1. Enter a value from 1–9 and press **Confirm**. Only 1–5 have been validated in live testing (vanilla and FIP installs, kickoff and tournament modes) — values above 5 are available but flagged as unverified.
2. The app waits for the match to reach a point where it can safely arm the change, then applies your chosen count for **both teams** — it automatically keeps waiting for the second team's first substitution if only one side was caught in time.
3. Check **"Auto-apply every match"** to have this re-armed automatically at the start of every match instead of pressing Confirm each time.

Status messages (`Waiting for match…`, `Armed…`, `Unrecognized FIFA build…`, etc.) report progress in real time. Safety checks run before anything is written to FIFA's memory, and the feature aborts without making changes if it can't verify it's safe to proceed.

<img src="images/custom-sub.png" alt="custom-sub" width="100%">
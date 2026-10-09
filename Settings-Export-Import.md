## Settings Export & Import

Share stadium/scoreboard/chants/etc. bindings between installs from the Settings tab: export selected `settings.ini` sections to a standalone `.ini` file, then import it back on another install with an explicit choice of mode:

- **Replace** — clears the destination section first, then writes the imported values.
- **Merge** — only fills in keys that are missing on the destination, leaving existing bindings untouched.

Import shows a conflict preview before anything is overwritten, so you can see exactly what will change.

<img src="images/export-ini-sections.png" alt="export-ini-sections" width="50%">
## Derby Assignments

A **derby** assignment targets one specific fixture instead of a team or a competition — a dedicated scoreboard, TV logo or movie for El Clásico, say. Movies already had this (`[DerbyMatch]`); scoreboards and TV logos now have it too. The key is `<home team id>vs<away team id>`, using the team ids the Dashboard shows, and the value is the pack's folder name:

```ini
[DerbyScoreBoard]
241vs243=LaLiga EA Sports

[DerbyTvLogo]
241vs243=LaLiga TV

[DerbyMatch]
241vs243=El Clasico Intro
```

- **The key is ordered.** `241vs243` only matches team 241 playing at home against 243; add a `243vs241` entry for the return fixture.
- **Priority**, most specific first: **round > tournament > derby > home team > default**. A pack assigned to the match's round or tournament therefore still wins over the derby one; the derby entry is what replaces the home team's (or the default) pack, typically in a friendly or in a competition with nothing assigned.
- **Where to assign it:**
  - **Assign Scoreboard** dialog (TVLogo/ScoreBoard Assignment) → Assignment Mode **Derby matchers**, with both teams already selected in FIFA. It saves the TV logo and the scoreboard you picked for that fixture; whichever one you leave on `default` is not written (if that fixture already had one, you're asked whether to reset it).
  - **F12 overlay** → Scoreboards, TV Logos or Movies tab → **Derby** scope.
  - **Settings Editor** → *Scoreboards → Derby Scoreboards*, *TV Logos → Derby TV Logos*, *Movies → Derby Movies*. The **Use Current Derby** button fills the key from the match on screen (it stays empty until both teams are known), or type it by hand.
- Each one needs its own module on (**ScoreBoard**, **TvLogo**, **Movies**), like any other assignment of that type.

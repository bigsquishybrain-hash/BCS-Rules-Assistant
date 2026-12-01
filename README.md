# BCS Rules Assistant

Rules assistant for The Gamers' **Battalion Combat Series** (series rules v2.0), in the same layout as the ASL Rules Assistant. Live at https://bigsquishybrain-hash.github.io/BCS-Rules-Assistant/

## Tabs
- **Rules in Play**: pick the game and scenario, switch optional rules on, errata on/off, add house rules and scenario SSRs. Precedence: house/SSR > scenario > errata > game rules > optional series rules > series v2.0.
- **Pre-Game**: set-up and first-turn checklist (1.0f, 1.0g) for the chosen scenario.
- **Turn Phases**: game-turn tracker (2.0) with the Formation Activation Sequence (3.0, steps a to j), the game's own rules for each phase, and your house rules.
- **Tables**: SNAFU, Second Activation, Combat, Engagement, Barrage/Attack by Fire, Isolation, Fatigue Increase and Retreat Execution, from the v2.0 Charts & Tables.
- **Ask**: Claude answers from the rules in play only, with citations. Inside the Claude app it uses Claude directly; on this site it uses your own Anthropic API key, stored only in your browser.
- **Rules Library**: search and browse series rules, game rules, scenarios, errata and notes. Each series rule shows the game rules and errata that name it.
- **Charts**: the series tables and each game's chart files.

## Games
Last Blitzkrieg, Baptism by Fire, Brazen Chariots (written for series v1.x, flagged), Panzers Last Stand, Arracourt, Valley of Tears, Inflection Point (Kalach and Chir), Danger Forward.

Text is extracted from the PDFs and can have small extraction glitches where a page has sidebars; every rule shows its PDF and page. The PDFs are the authority.

## Updating
Bump `VERSION` in `sw.js` with each release so installed copies refresh.

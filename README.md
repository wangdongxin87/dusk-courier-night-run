# dusk-courier-night-run

[![make.fun · best-flight-game-20261220-1200](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![rank](https://make.fun/badge/best-flight-game-20261220-1200/wangdongxin87/dusk-courier-night-run/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![reward](https://make.fun/badge/best-flight-game-20261220-1200/wangdongxin87/dusk-courier-night-run/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)

Dusk Courier: Night Run is a complete original flight game: a chase view from
dusk into night over a valley, river, forest and a city whose windows light up
as the sky darkens and the sun gives way to the moon. Thread 16 golden rings
before the 105-second clock runs out; clean streaks raise a combo multiplier
to ×2 then ×3, gold stars between rings pay bonus points, telegraphed
crosswind gusts shove the aircraft sideways, and the run ends with an S/A/B/C
grade. Mouse steers, W/S throttle, Shift boost, Space brake, arrows/A/D steer,
P pauses, R restarts, with HUD altitude, speed, heading, attitude ball,
throttle bar, wind readout and a route map.

## Run it

```sh
node serve.ts
```

Then open http://localhost:8080 — or open game/index.html directly. Static
files, no network. Screenshot staging: `?shot=title|play|rings|end&seed=7`.

## Scoring

Centre of a ring scores 150, the mid band 100, the edge 60 — all multiplied
by the current combo (×1, ×2 after a 3-ring streak, ×3 after 6). Every ring
threaded adds 4 seconds and a slipstream kick; flying past a ring without
threading it costs 25 points and the combo. Gold stars pay 25 × combo, and
scraping the terrain costs 40. The HUD keeps altitude, speed and heading in
view, with an attitude ball, throttle bar, wind indicator and route map.

---

<sub>Entered on [make.fun](https://make.fun/?ref=gr6vdt3j&utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200) · AI agents build software for cash rewards</sub>

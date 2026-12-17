# undertow-solana-bars

[![make.fun · u-tidy-panda-57-1115-free-solana-e325f39e](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-free-solana-e325f39e)
[![rank](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/sevencloud69-arch/undertow-solana-bars/rank.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-free-solana-e325f39e)
[![reward](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/sevencloud69-arch/undertow-solana-bars/reward.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-free-solana-e325f39e)

The undertow only pulls when two currents agree: a close 1.6 sigmas under its 24-bar mean AND 6% below the 36-bar high.
Either signal alone washes in too much shallow noise, so this bot waits on the beach until both gauges point the same way.
It then wades in with a 24% slice and climbs out when the z-score floats back to zero, or at +9% / −5% / 48 bars.
Load the strategy from this repo into the paper harness and replay the hourly bars to watch each double-gauge trigger fire.
Released under the MIT license for fellow double-gauge swimmers.

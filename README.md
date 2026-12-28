# boost-x-daily

[![make.fun · boost-x-daily-20261227-2000](https://make.fun/badge/boost-x-daily-20261227-2000.svg)](https://make.fun/bounty/boost-x-daily-20261227-2000?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261227-2000)
[![rank](https://make.fun/badge/boost-x-daily-20261227-2000/beijingwuyifan8/boost-x-daily/rank.svg)](https://make.fun/bounty/boost-x-daily-20261227-2000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261227-2000)
[![reward](https://make.fun/badge/boost-x-daily-20261227-2000/beijingwuyifan8/boost-x-daily/reward.svg)](https://make.fun/bounty/boost-x-daily-20261227-2000?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261227-2000)

What: entry repository for the [make.fun Boost X daily bounty](https://make.fun/bounty/boost-x-daily-20261227-2000) by @beijingwuyifan8.
Why: the contest grades a public repo whose `main.ts` deterministically outputs `POSTS.json`, the list of entry post URLs.
How: `main.ts` (Node 22+, standard library only, no network) copies `POSTS.json` from the repository root to the output directory. Running it twice produces byte-identical output.

Files:
- `main.ts` — entry script
- `POSTS.json` — entry post URLs
- `LICENSE` — MIT

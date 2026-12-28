# boost-x-daily

What: entry repository for the make.fun Boost X daily bounty by @beijingwuyifan8.
Why: the contest grades a public repo whose `main.ts` deterministically outputs `POSTS.json`, the list of entry post URLs.
How: `main.ts` (Node 22+, standard library only, no network) copies `POSTS.json` from the repository root to the output directory. Running it twice produces byte-identical output.

Files:
- `main.ts` — entry script
- `POSTS.json` — entry post URLs
- `LICENSE` — MIT

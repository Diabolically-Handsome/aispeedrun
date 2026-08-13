# aispeedrun.ai

**The leaderboard for learned speedruns** — where neural networks race the
clock, and every run is verified by determinism.

Three rules, fixed before the first record:

1. **Learned policies only.** Scripted tool-assisted runs have a home
   (TASVideos); human runs have a home (speedrun.com). This board is for
   agents that *learned* to play.
2. **Verified by construction.** A submission is a checkpoint hash, a seed,
   and a replay; deterministic engines re-execute every run before it ranks.
3. **Permanent.** Not a seasonal competition. Records stand until they fall,
   and fallen records keep their pages.

First category in preparation: **Diablo I**, built on
[AlphaDiablo / DiabloGym](https://github.com/Diabolically-Handsome/AlphaDiablo).

First published evidence release: **AlphaZuma V1** for *Zuma's Revenge* —
14 structured-state deterministic-simulator IL runs, each with a blind seed,
checkpoint and trajectory hash, accepted replay video, and explicit timing
boundary. The release deliberately makes no original-client RTA world-record
claim. See [`zuma-alphazuma-v1.html`](zuma-alphazuma-v1.html) and the canonical
[`records/alphazuma-v1-2026-08-13.json`](records/alphazuma-v1-2026-08-13.json).

Static site, no build step: edit `index.html`, push, done.

# token-radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/Minghixn/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/Minghixn/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token Launch Radar: every protocol DefiLlama tracks that records no token, ranked by an implied value priced from the market's own live-token comparables (model radar-2), with a 6-step farm plan per protocol. 198 rows: all 40 watchlist protocols plus 158 early finds outside the watchlist.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

At grading time the sealed input is mounted at `/input`, which `main.ts` reads by default. For a local run, point it at your kit's copy instead:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <path-to-your-kit>/input/snapshot.json
```

Then open `out/dashboard/index.html`. No network is used at runtime; all data is embedded in `out/data.js`.

## 2026-12-02 note

`main.ts` now loads the sealed snapshot through a `loadSnapshot` helper: a missing file, an unreadable file or bad JSON ends with one clear stderr line (exit 2 for a missing file, 1 otherwise) instead of an uncaught stack trace. The program's output is byte-identical — verified by diffing `out/` before and after the change.

The sealed snapshot is intentionally not committed in this repo — the grader mounts it at `/input`; local runs pass `--input` to the kit's copy.

---

<sub>Entered on [make.fun](https://make.fun/?ref=YOUR_REFERRAL_CODE&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>

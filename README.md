# Undervisited Radar v4 — rank the next breakout

[![make.fun bounty](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![rank](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/Francis-G-Liu/undervisited-radar/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![reward](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/Francis-G-Liu/undervisited-radar/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)

An entry for make.fun's "Undervisited Radar: Rank the Next Roblox Breakout"
bounty ($500 in USDC): given one snapshot of game records, name up to ten
games under 25,000 total visits that are likeliest to pass 100,000 visits
within the following 30 days, likeliest first.

## How it works

The snapshots come from a simulation in which each game has a current
daily level, a growth rate that may persist or fade, and a staying power
that shows noisily in its favorites share and session length, while the
whole platform drifts by week kind. For every eligible game the program:

- estimates the level and growth from the 14 daily counts, robustly, so a
  one-day spike that is already decaying is discounted rather than
  extrapolated;
- projects the next 30 days with growth decaying toward the platform
  drift (the median recent-vs-earlier trend of established games) at a
  pace set by staying power;
- scores the game with an ensemble of a logistic regression and a small
  gradient-boosted tree model over these quantities plus cross-sectional
  ranks, fitted on the 12 public practice snapshots and validated by
  leave-one-snapshot-out cross-validation;
- reads the kind of week off the platform drift (a nothing-broke-out
  week gets an empty list), rescales probabilities to the kind's
  expected breakout count, and picks the list length that maximises the
  expected pass rate under the competition's discounted-gain score,
  simulated with a fixed seed so repeated runs write identical bytes.

## Run

The grader runs `main.py` once per case: it reads `/input/<id>.in` and
writes `{"ranked": [...]}` to `/output/<id>.out`. For a local check:

```
python3 main.py <input.in> <output.out>
```

Python 3.13, standard library only, deterministic output, well under the
2-second per-case cap.

## License

MIT — see `LICENSE`.

---
Built for make.fun: https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4?ref=weyfgvzj

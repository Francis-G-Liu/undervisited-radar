# Undervisited Radar — rank the next breakout

[![make.fun bounty](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![rank](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/Francis-G-Liu/undervisited-radar/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![reward](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/Francis-G-Liu/undervisited-radar/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)

An entry for make.fun's "Undervisited Radar: Rank the Next Roblox Breakout"
bounty ($500 in USDC): given one snapshot of game records, name up to ten
games under 25,000 total visits that are likeliest to pass 100,000 visits
within the following 30 days, likeliest first.

## How it works

For each eligible game the program estimates, from its 14 daily visit
counts, its current daily level and its growth rate, then projects the
next 30 days:

- Growth is fitted on log counts over several windows; a one-day spike
  whose peak is already days old and decaying is discounted through its
  post-peak slope instead of being extrapolated.
- Projected growth decays toward the platform-wide drift (the median
  recent-vs-earlier trend of established games) at a pace set by the
  game's staying power, proxied by its favorites share and average
  session length.
- An ensemble of a logistic regression and a small gradient-boosted tree
  model, fitted on the 12 public practice snapshots, turns these
  quantities into a breakout probability per game.
- The platform drift also identifies the kind of week (quiet, normal,
  viral, or a week where nothing broke out — the last gets an empty
  list). Probabilities are rescaled to the kind's expected breakout
  count, and the list length is chosen by simulating outcomes under the
  competition's discounted-gain score, so extra picks are only named
  when they are expected to pay for themselves.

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

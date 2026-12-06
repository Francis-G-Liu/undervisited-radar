# Undervisited Radar — rank the next breakout

[![make.fun bounty](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![rank](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/Francis-G-Liu/undervisited-radar-v3/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![reward](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/Francis-G-Liu/undervisited-radar-v3/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)

An entry for make.fun's "Undervisited Radar: Rank the Next Roblox Breakout"
bounty ($500 in USDC): given one snapshot of game records, name up to ten
games under 25,000 total visits that are likeliest to pass 100,000 visits
within the following 30 days, likeliest first.

## How it works

Each eligible game is described by 39 features computed from its daily
visit series and snapshot fields:

- Level and trend: log level (raw and fitted), log-growth slopes over the
  full window, the last 7 days and the last 4 days, acceleration, a
  reliability-shrunk slope pulled toward the platform drift, and a
  t-statistic-style slope strength.
- Spike shape: recent-vs-earlier ratio, drop from the peak day, post-peak
  slope, days since peak, last-day jump, volatility, fraction of up days,
  three-day concentration and three-day momentum.
- Staying power: favorites share, log average session length, and a
  within-snapshot percentile blend of the two.
- Reachability: current visits, the log gap to 100,000, the constant
  daily growth that would just reach 100,000 in 30 days, and 30-day
  projections under several growth-decay half-lives — including one whose
  half-life is set by the game's staying power — each expressed against
  that required growth.
- Context: game age, a new-game flag, launch-day level, active-day count,
  the platform drift itself, and within-snapshot percentile ranks of
  level, slope and projection.

The platform drift is estimated from established games (25,000+ visits):
the median log-slope and the median recent-vs-earlier log ratio. Those
two numbers classify the week:

| week | rule | expected breakouts |
| --- | --- | --- |
| viral | slope > 0.012 or ratio > 0.11 | 14 |
| none | slope < -0.016 and ratio < -0.13 | 0 |
| quiet | slope < -0.0018 or ratio < -0.02 | 3 |
| normal | otherwise | 6 |

Breakout probabilities come from a three-member ensemble combined by
rank averaging (mean of the members' percentile ranks):

- two gradient-boosted tree classifiers (depth 3, 160 trees, learning
  rate 0.06, min leaf 25, row subsample 0.8; three seeds each), one on a
  31-feature base set and one on all 39 features;
- a gradient-boosted regressor (200 trees, learning rate 0.05) that
  predicts log final visits, mapped through a logistic curve centered on
  log 100,000.

The list length is chosen to maximize the expected competition score:
probabilities are first rescaled (odds scaling, factor clamped to
0.15–6.0) so their sum matches the week's expected breakout count, then
3,000 fixed-seed Monte Carlo draws (Bernoulli over the top 15 plus a
Poisson residual) score every candidate list length under the
discounted-gain formula. A week classified as "none" returns an empty
list unless the top probability reaches 0.5, in which case it is treated
as a weak week with 2.5 expected breakouts — this keeps a misread quiet
week from being zeroed while still answering empty on genuinely dead
weeks.

All model constants are embedded in `main.py` as plain tuples; the
program is Python 3.13 standard library only, uses no network, and is
fully deterministic.

## Validation

Leave-one-snapshot-out cross-validation over the 12 practice snapshots
(full pipeline: drift classification, rescaling and Monte Carlo list
length, with the ensemble refit on the other 11 snapshots each time)
gives a mean competition score of **0.7793**:

| snapshot | week | LOO score |
| --- | --- | --- |
| p01 | quiet | 0.61 |
| p02 | quiet | 0.61 |
| p03 | quiet | 0.77 |
| p04 | normal | 0.41 |
| p05 | normal | 0.83 |
| p06 | normal | 0.53 |
| p07 | viral | 0.89 |
| p08 | viral | 0.85 |
| p09 | viral | 0.85 |
| p10 | none | 1.00 |
| p11 | none | 1.00 |
| p12 | none | 1.00 |

By week type the LOO means are quiet 0.66, normal 0.59, viral 0.86 and
none 1.00 (all three no-breakout weeks correctly answered with an empty
list). Weighted by the hidden set's composition this corresponds to
roughly 96/100.

The shipped model (trained on all 12 snapshots) scores 0.8531 mean on
the practice snapshots in-sample and reproduces the worked example
(`ex1` → `["g114"]`). Local checks: every practice case runs in under
1 second (cap: 2 seconds), two runs of the same input are byte-identical,
outputs are written with mode 0644 in a 0755 directory, and malformed or
degenerate inputs still produce a valid `{"ranked": [...]}` answer.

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

# Undervisited Radar — Rank the Next Roblox Breakout

[![competition](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![rank](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/bingx12/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![reward](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/bingx12/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)

An offline forecaster for the make.fun bounty
[Undervisited Radar: Rank the Next Roblox Breakout](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4).
It reads one snapshot of Roblox game records and writes a ranked shortlist of
the games under 25,000 total visits most likely to pass 100,000 visits within
the following 30 days.

## How it works

`main.py` (Python 3.13, standard library only) reads the snapshot from
`$MAKEFUN_INPUT_DIR/<id>.in` (default `/input`) and writes
`{"ranked": [...]}` to `$MAKEFUN_OUTPUT_DIR/<id>.out` (default `/output`).
It runs in ~60 ms per snapshot, is fully deterministic, and needs no network.

1. **Trend fit, not a sort by last-day visits.** For each game it fits a
   log-linear trend to its daily visits, winsorized at 3x the median so a
   one-day spike cannot masquerade as a level. The fit runs on the *active
   window* — from the game's first non-zero day — so a game launched 3 days
   ago is judged on its 3 real days, not on 11 pre-release zeros. The fit
   yields a current level and a daily growth rate.
2. **30-day projection.** Daily visits are projected geometrically at the
   fitted rate (capped at +18%/day, floored at −5%/day) for a persistence
   horizon of 25 days, then flat. The horizon stretches for games with a
   high favorites share and long average sessions (staying power). The
   projected 30-day total, divided by the visits still needed to reach
   100,000, is the breakout score; a penalty for a noisy (non-smooth) fit
   discounts spike-and-fade shapes.
3. **Threshold, not fixed top-N.** Only games scoring above a global
   threshold are listed (at most 10), so a weak week yields a short list
   instead of ten guesses.
4. **Week-type gate.** The median trend of established games (≥ 25,000
   visits) plus the platform's total-visit drift reveals the kind of week.
   When both are clearly negative, nothing is breaking out and the answer is
   the empty list — a no-breakout week passes only on an empty list.

## Validation

Tuned and checked on the kit's 12 public practice snapshots (3 quiet, 3
normal, 3 viral, 3 no-breakout), scored with the kit's own checker at the
0.4 bar:

| week | p01 | p02 | p03 | p04 | p05 | p06 | p07 | p08 | p09 | p10 | p11 | p12 |
|------|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
| score | 0.39 | 1.00 | 0.53 | 0.56 | 0.64 | 0.67 | 0.57 | 0.86 | 0.71 | 1.00 | 1.00 | 1.00 |

Mean practice score 0.74; 11 of 12 weeks pass the 0.4 bar (p01, a 2-breakout
week, scores 0.39 — one of its breakouts is a 3-day-old game whose last days
decline). Leave-one-week-out re-tuning gives a mean held-out score of 0.73
with the same 11/12 pass rate, so the parameters are not fitted to any
single week. The brief's example (`ex1`) scores 1.00. The program is
deterministic (same input twice → byte-identical output) and never crashes
on empty, malformed, or all-ineligible inputs — it answers with an empty
list and exits 0.

## Layout

- `main.py` — the forecaster (the entry point).
- `README.md` — this file.
- `LICENSE` — MIT.
- `.makefun/owner.json` — claim file naming the entrant's wallet.

---

Play on make.fun: https://make.fun/r/k6eq9xtw — bounty:
https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4?ref=k6eq9xtw

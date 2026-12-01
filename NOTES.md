# BTC Race 24h-03 — notes

## Contract
- Slug `btc-race-24h-20261201-1800`, $100 / 50 places, OBJECTIVE live race.
- Capital $1,000 USDC, long only, max 1 position, up to 100% equity.
- Costs: 4 bps fee + 2 bps slippage per leg + constant-product impact vs the
  bar's open depth (~14 bps per leg at full size on this tape's ~$700k depth;
  full round trip ~40 bps).
- Dev gate: net PnL > $0 on the 1,440-bar dev tape. Race bar: >= 1 trade and
  max drawdown <= 25% on the fresh 24h window starting Wed 3 Dec 01:15 WIB.
- Entries close Wed 3 Dec 01:00 WIB; result due 25 Dec. Fee null.

## Strategy: dip-buy-and-hold (same family as the 24h-02 winner, re-validated)
Buy the first close >= 0.5% below the window's first open, full size. Exit on
take-profit (+2% of cost), trailing stop (-2% from peak value — widened from
1.5%: identical on three tapes, +$5 better on the fourth), or hard stop (-2%
of cost). Re-arm after an exit. Fallback market buy at tradable bar 1200 if no
trade has happened yet (never triggers on any of the four tapes tested; it
exists so a dip-less final window still trades).

## Why not the house momentum baseline
On the dev tape momentum scores +$29.67 vs our +$17.54 — but it FAILS the dev
gate on the range-bound 30 Nov tape (-$3.26), and buy-and-hold fails there too
(-$2.77). The final window is fresh; the pick is by worst case across four
independent 24h tapes, not by dev-tape rank. Dip-buy is the only candidate
with a positive worst case.

## Validation (kit `grade-local --driver process`, exact harness)
| Window | Dip-buy | Momentum | Buy-and-hold |
|---|---|---|---|
| Dev tape (1 Dec) | **+$17.54** (1 RT, DD 1.54%) | +$29.67 | +$25.26 |
| Out-of-sample 30 Nov | **+$20.21** (DD 1.00%) | -$3.26 | -$2.77 |
| Out-of-sample 23 Nov | **+$21.44** (DD 0.34%) | +$34.94 | +$32.17 |
| Out-of-sample 17 Nov | **+$23.54** (2 RT, DD 1.7%) | +$2.45 | +$1.07 |
| Worst case | **+$17.54** | -$3.26 | -$2.77 |

- Dev tape, two grade-local runs: identical PnL +$17.543324, identical
  action_log sha, 0 rejected orders, guardrails met. A Python prototype with
  the kit's exact fill model predicted +$17.54 to the cent before the first
  grade-local run, and reproduced the 24h-02 harness result (+$20.21) exactly.
- House baselines, dev tape: EMA-cross -$107.37 (72 trades), RSI-Bollinger
  -$14.90, ADX-momentum -$40.00, hold-cash $0.00.

## Honest limits
The final window is fresh, unseen bars. This bot makes at most a few trades
and its edge is a single well-timed dip entry; if the race window trends
straight up with no 0.5% dip, the fallback buys late and the result depends
on the last 4 hours. If it dips and keeps falling, the 2% hard stop caps the
loss near -$24. No strategy can guarantee a win on unseen bars.

## Files
- `main.ts` — the bot (bars-replay/v1, Node 22, erasable TypeScript).
- `vendor/makefun-bars.ts` — byte-identical copy of the kit's SDK shim.
- `NOTES.md` — this file.

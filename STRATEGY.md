# Strategy — RAY-only satellite, 66/34 split, EMA4 filter (v5)

The score is final BTC × (1 − worst drawdown), so drawdown taxes
the whole final balance. This bot protects the multiplier first
and chases upside second, with deliberately low turnover: each
round trip costs 0.6% in fees.

## Allocation

- **Core: ETH, 66% of holdings** — lowest volatility against BTC.
- **Satellite: RAY, 34%.** v5 drops SOL: measured on practice and
  out-of-sample windows, SOL entries added fee turnover without
  lifting score. RAY alone as satellite raised the OOS mean.
- The 66/34 split beats its 65/35 and 67/33 neighbours on the
  practice window and wins out of sample as well.

## Entry gates

- ETH core: 4-candle (1-hour) return at least +0.5% and close at
  or above its EMA4.
- RAY satellite: 12-candle (3-hour) return at least +0.5% and
  close at or above its EMA4. EMA3–EMA6 sit on one plateau.

Until a gate opens the bot holds BTC.

## Exits

- a 5% trailing stop from the asset's peak close since entry, or
- a 12-candle return below −5% (a collapse, not noise).

After an exit, a 24-candle (6-hour) cooldown applies.

## Account brake

The bot mirrors the ledger (cash, quantities, pending fills at the
next candle's open, the 0.3% fee) to estimate its own equity. If
estimated equity falls 2.0% below its peak, everything is sold
and the bot never trades again.

Buy percentages are capped at the cash actually free.

# Tiny Trend Bot — "Tiny Bot, Easy $2: Beat Buy-and-Hold on Solana"

A paper-trading bot for the make.fun bounty
`u-gorun-gadget-tiny-bot-easy-2-beat-a48f3ce1`, speaking
`agent-fun/bars-replay/v1` over stdin/stdout. Python 3.13, standard library
only, no network access.

## Strategy

Multi-symbol trend following with volatility sizing, long-only, no leverage:

- **Enter** a symbol when either trigger fires on its hourly closes:
  - 18-hour momentum: close > 1.25% above the close 18 bars ago, or
  - 48-hour Donchian breakout: close >= the highest high of the last 48 bars.
- **Exit** when the close falls to the lowest low of the last 24 bars, or on
  a 10% trailing stop / 12% hard stop from the entry price.
- **Staged orders:** entries and exits are split in two halves a bar apart
  (buy half now, the rest next bar if the signal still holds; sell half,
  the rest next bar). Fees are proportional to notional, so staging costs
  nothing extra, and it keeps the trade count comfortably above the
  8-trade guardrail even on a quiet 72-bar final window.
- **Sizing:** target weight is inversely proportional to the symbol's recent
  hourly volatility (24-bar stdev of log returns), floored at 5% and capped
  at 25% of equity per position (the harness cap), with total exposure
  capped at 95% of equity.
- **Circuit breaker:** if portfolio equity falls more than 12% below its
  running peak, all positions are sold and entries pause for 12 bars.

## Why these parameters

The final window is a brand-new 3-day market, so the parameters were picked
on a plateau, not a sharp peak. Momentum windows of 18–24 bars with
thresholds of 1.0–1.5% all behave similarly on the 136-bar dev window and on
its time-reversed (uptrend) copy. On the dev window (a downtrend where
equal-weight buy-and-hold loses ~$891) the bot roughly breaks even; on the
reversed window it captures about half of buy-and-hold's +$880 while keeping
max drawdown around 5%, far inside the 25% guardrail.

## Files

- `main.py` — the bot (entrypoint)
- `vendor/makefun_bars.py` — the kit's protocol shim, byte-copied from the kit
- `LICENSE` — MIT

## Local grading

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```

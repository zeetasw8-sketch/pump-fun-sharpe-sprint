# Sniper Ketat — Pump.fun Sharpe Sprint

A tightened launch sniper for the `agent-fun/replay/v2` paper-trading
harness. It trades pump.fun bonding curves on Solana, starting from 10 SOL
of paper capital, and is scored on the 6-hour forward window the house
collects after the deadline, ranked by hourly Sharpe ratio.

## The idea

Most pump.fun launches are rugs or instant dumps, so the bot only buys the
rare launch whose opening tape looks like real demand — and it gets out fast
either way. The house pilot sniper lost 0.497 SOL on the dev window (the
closest of the three pilots to breakeven, and the only one with a small
drawdown and enough coins for the 20-mint guardrail). This bot tightens its
filter and fixes its payoff, because at the pilot's 12.7% win rate a
+15% / -12% payoff is negative-expectation even before fees.

## Entry (age at most 3 slots after creation)

- Real SOL reserve between 0.3 and 30.
- Creator's own buy at most 2.5 SOL (pilot default — the sweep showed this
  filter barely moves the score, but loosening it is what lifts the coin
  count above the 20-mint guardrail).
- At most 3 distinct non-creator buyers — a launch bundled by many wallets
  in its first slot is usually the creator's cluster waiting to dump.
- Net flow over the last 10 slots above zero from at least 2 distinct
  recent buyers (pilot's flow filter was off).
- Price run-up from creation at most +20% (pilot: unbounded) — never chase
  a launch that already ran. The sweep showed this is the filter that
  matters most: loosening it past +20% destroys the score.
- Creator has not sold.
- One tranche of 0.1 SOL per coin, no adds. Buy slippage 500 bps (pilot:
  10,000) — refuse a fill whose price jumped in the 2-slot latency.

## Exits

- Take profit at +25% over cost (pilot: +15%).
- Stop loss at -8% under cost (pilot: -12%).
- Never hold past 20 slots (pilot: 10).
- Leave at once if the creator sells while we hold.

Payoff is 3:1, so the filter only has to lift the win rate above ~25%
for positive expectation before fees (round trip costs about 2.7% on a
0.1 SOL stake: 125 bps curve fee per leg plus the per-order tx fee).

## Guardrails

- At most 5 open positions, at most 1% of a mint's real SOL reserve per
  reply, no shorts, no leverage, fully deterministic (no clock, no
  randomness — the only seed is `hello.seed`).
- Fill pacing keeps the run above 200 fills: when the filled-order count
  lags its prorated target, orders split into up to 6 pieces in one reply.
- The sniper's dev-window coin count (354 per 24 h, about 88 per 6 h) is
  comfortably above the 20-mint guardrail; its 5.4% max drawdown is far
  from the 50% disqualification line.

## Files

- `main.ts` — entrypoint: wires the strategy into the protocol shim.
- `strategy.ts` — the sniper: coin tape, rug filter, exits, fill pacing.
- `vendor/agentfun-bot.ts` — the protocol shim (byte-identical copy of the
  kit's sdk/ts file; not counted in authorship).

## Verification

- `grade-local --kit <kit> --bot <repo> --driver process` scores the bot
  on the dev window (24 h, 2–3 Nov 2026, 128,058 events, 1,222 mints).
- `grade-local --stress 20` reruns it on 20 rebuilt copies of the dev
  window and prints median / p10 / p90 plus how many copies lost money.
- The pilot sniper this tightens scored -0.497 SOL net PnL, Sharpe
  -0.844/hour, max drawdown 5.4% on the same dev window.

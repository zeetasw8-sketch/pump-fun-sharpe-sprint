# Pump.fun Sharpe Sprint — Submission

- Competition: `u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532`
- Title: Pump.fun Sharpe Sprint — Cleanest Paper Bot Wins
- Prize: $2 (1st $1, 2nd $0.60, 3rd $0.40), top 3, ranked by hourly Sharpe ratio on the 6-hour forward window after the deadline
- Deadline: 29 Nov 2026 00:00 WIB (2026-11-28T17:00:00Z)
- Submission ID: `01a21ddc-1ab0-709f-9b4f-69d82091a72e`
- Stage: checked
- Commit: `06db354ddeb24315aa1e75fc5814bb9ac2648d20`
- Root: `2eab72f4ab154b56dca6bb147bfe3c5a31189737` (drand round 34330728)
- Repo: zeetasw8-sketch/pump-fun-sharpe-sprint
- Claim code: AF-RDFPD-8SWSB-VTV6W-4DX1E

## Bot

"Sniper Ketat" — a tightened pump.fun launch sniper. Entry age <= 3 slots,
real SOL 0.3–30, dev buy <= 2.5 SOL, at most 3 distinct non-creator buyers,
net flow over last 10 slots > 0 from >= 2 recent buyers, run-up <= +20%
(12_000 bps), creator not sold; one 0.1 SOL tranche per coin, buy slippage
500 bps; exits TP +25%, SL -8%, max hold 20 slots, exit on creator sell.

## Dev result (grade-local, --driver process)

- Net PnL: -0.079 SOL (pilot sniper: -0.497 SOL)
- 366 fills over 91 coins, 91 round trips, win rate 8.8%, max drawdown 0.9%
- Guardrails met (72 coins hold a round trip >= 0.01 SOL)
- Stress (20 copies): all 9 visible runs -0.04 to -0.09 SOL — consistently
  slightly negative, no proven edge; the final 6-hour window is a lottery.

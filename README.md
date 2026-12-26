# Hourly Solana Trading Bot Sprint (Dec 26)

[![make.fun competition](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2.svg)](https://make.fun/c/u-anhtan7d123-hourly-solana-trading-bb48c7e2)
[![make.fun rank](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2/AndryXSad/hourly-solana-20261226-01/rank.svg)](https://make.fun/c/u-anhtan7d123-hourly-solana-trading-bb48c7e2)
[![make.fun reward](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2/AndryXSad/hourly-solana-20261226-01/reward.svg)](https://make.fun/c/u-anhtan7d123-hourly-solana-trading-bb48c7e2)

Deterministic TypeScript trading bot for the make.fun hourly Solana bars
replay (FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH, WIF).

Strategy: the seven symbols move together, so the bot mainly decides total
exposure. It starts 28% invested equal-weight, then every six hours sets
exposure from the equal-weight index momentum over the trailing 18 hours
(12% base, rising toward 95% in a confirmed uptrend, falling to cash in a
downtrend). A six-hour drop worse than 3% cuts exposure to zero between
rebalances. Orders only fire when a symbol is at least 2% of equity from
its target, keeping fees, slippage and pool impact from eating the signal.
A late-window guard makes one small real trade if fills are scarce, so the
minimum-trades guardrail holds even in a quiet window.

Run: `node main.ts` speaks the agent-fun/bars-replay/v1 line protocol on
stdin/stdout via the vendored SDK in `vendor/makefun-bars.ts`. No clock, no
randomness, no environment, no file writes; two runs are byte-identical.

Bounty: https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-bb48c7e2

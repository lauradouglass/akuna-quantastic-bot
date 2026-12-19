# Akuna Quantastic: pricing and market making for binary options

I built Quantastic for an Akuna Capital trading competition simulator. The final submission-style artifact is [`2026_v13_eureka.py`](2026_v13_eureka.py), a single Python 3.11+ file that implements the simulator's market-maker callbacks. It is not a brokerage bot or a standalone exchange.

## The problem

Each option pays 1 if a weighted sum of the underlying values meets its strike at expiry, and 0 otherwise. The simulator supplies a policy-rate grid and two simulated AI company valuations. I needed to price vanilla and multi-leg contracts, quote both sides, and accept or reject fill-or-kill requests without losing track of correlated exposure or cash at risk.

## How the final bot works

1. **Price to the contract.** For a binary option, the theoretical value is the model probability of its payoff event, not a forecast of the payoff's magnitude. For rate-only contracts, the bot propagates a mean-reverting up/down/stay transition distribution on a discrete rate grid. For a single company, it integrates a conditional lognormal tail probability over possible terminal rates. For a zero-strike long/short company spread, it prices the equivalent log-ratio event. For other multi-leg baskets, it falls back to simulation.
2. **Learn from limited data.** The history informs rate transitions and company log-return parameters. The model distinguishes rate sensitivity, shared sector shocks, and idiosyncratic noise. Estimates are shrunk toward priors when observations are sparse, and live observations can update the fit. The bot has a fallback when history is too short or re-estimation fails.
3. **Quote for risk, not just fair value.** The quoted midpoint shifts away from accumulating inventory and aligned factor exposure. The width incorporates binary payoff variance, parameter uncertainty, adverse post-trade price moves, and equity stress. Sizes and FOK acceptance account for worst-case contract loss, available cash, and capital concentration.
4. **Measure execution separately.** The final revision records realized versus predicted edge by execution source. Settlement updates cash, positions, and collateral once per option; it also updates the calibration used to demand more edge when an order type has underperformed its model estimate. Per-counterparty markouts increase caution against adverse selection. These are simulator diagnostics, not evidence of profitable production execution.

## What changed across attempts

The early framing was primarily a better probability model. By the late versions, I had split pricing into specialized and fallback cases and treated quoting, cash reserves, and settlement as equally important. Comparing v12 and the final file shows a concrete late change: v13 accumulates realized-minus-predicted edge at settlement and feeds it back into the FOK decision. A low-volatility smoke case can pass even if that extra machinery makes no difference, so I wouldn't treat a better pricing check as proof of better returns.

The archived v13 simulator output shows a six-contract pricing fixture marked **PASS** (reported maximum error **0.0000** on that fixture), plus a small run against the **Stalemate Quoter** ending at **10.12** from **10.00** simulator units with no bankruptcy. That is one recorded run, not an official competition placement or a guarantee across seeds or opponents. The original prompts, logs, and earlier versions are not part of this repository.

## Reuse and next steps

The file contains the contract and parameter types and the `MarketMaker` implementation. Import or submit it to the original harness to supply market observations and drive quote, FOK, trade, and step callbacks. The simulator is not included. A useful follow-up is a fixed-seed evaluation across simulated regimes that reports pricing error by contract family, P&L by execution source, drawdown, and solvency separately.

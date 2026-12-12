# Replay testing protocol

This is an evolving discretionary research protocol, not a verified trading edge.

- Instrument: MNQ replay; examine MES for SMT where possible and record when unavailable.
- Entry window: 09:30–11:00 America/New_York. Record exits after 11:00 separately.
- Entry: confirmed 1m, 2m, or 3m inverse fair value gap, in the context of a higher-timeframe sweep, FVG, or continuation. Review 5m, 15m, 30m, 1h, 4h and daily context as practical.
- Record known liquidity, exact stop, target, estimated entry/stop slippage and commission. Intended risk $300–$500; modeled reward must be at least risk. Manually apply a $1,000 daily loss limit; gaps and slippage can exceed it.
- Identify news releases and timing, particularly 08:30 and 10:00 ET. Record whether the trade crosses a release; do not assume a news filter works without testing. Fixed replay slippage does not model all news conditions.
- Preserve each actual simulated trade, rejected candidate, no-trade day, and any rule change. Label post hoc scenarios as hindsight and never add them to realized results. Note unobserved intervals or timeframes.
- Compare variations by sample size, expectancy after costs, win rate, profit factor, average risk and reward/risk, drawdown and time-of-day. Hold out later periods to assess overfitting; results can deteriorate and cannot be guaranteed.
- When possible, identify pre-existing targets and invalidation levels before seeing the outcome. A missed target or a trade that later reverses does not prove a wider stop is superior.
- Current manual work began in December 2023; it has not completed a year or a three-year sample. See the journal for individual results and coverage limitations.

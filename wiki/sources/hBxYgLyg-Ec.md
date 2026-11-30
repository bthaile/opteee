---
type: source
title: "The Art of Pricing Implied Volatility | The Options Trench"
video_id: hBxYgLyg-Ec
url: https://www.youtube.com/watch?v=hBxYgLyg-Ec
date: 2026-11-29
series: options-trench
format: [education, analysis]
experts: [eric]
mentions: []
securities: [spy, spx, fcoj]
concepts: [implied-volatility, realized-volatility, volatility-risk-premium, gamma, theta, delta-hedging, volatility-term-structure, volatility-smile, skew, iv-rank, implied-volatility-percentile, variance, hedging-frequency, market-microstructure, liquidity, relative-value, cross-sectional-momentum, term-structure, straddle, vega, delta-neutral, hedging-costs, slippage, volatility-forecasting, garch, stochastic-volatility, mean-reversion, moneyness, delta-selection, market-efficiency, order-flow, pairs-trade]
strategies: [delta-neutral, long-straddle, short-straddle, pairs-trade, relative-value-trade, volatility-trading, delta-hedging]
saga: null
part: null
confidence: high
---

# The Art of Pricing Implied Volatility | The Options Trench

## Summary

This episode explores the mechanics of pricing and valuing implied volatility in options markets, with emphasis on how to contextualize vol across different measurement frameworks. Chris and Eric discuss the relationship between implied vol, realized vol, and variance; the practical challenges of delta hedging and liquidity management during market stress; and how to identify mispricings by comparing liquid markets to less-liquid assets. The core insight is that volatility measurement methodology determines the trading conclusions you reach, and no single metric tells the complete story.

## Key takeaways

- **Gamma vs. theta tradeoff [00:01–02:50]**: In delta-neutral books, P&L for short-dated options (< 1 month) is driven by the cost of gamma (theta decay). Gamma P&L depends on squared returns (variance), not directional moves. This is why absolute vol points matter more than percentage premiums when comparing edges at different vol levels.

- **Variance vs. vol points [11:30–15:29]**: A 10 vol-point premium at 40 vol represents 900 variance points; a 5 vol-point premium at 15 vol represents 125 variance points. Absolute variance points drive realized P&L, but position sizing scales inversely with gamma—lower vol positions require larger notional size to maintain fixed gamma exposure, creating a tension between edge measurement and practical execution.

- **Hedging frequency and variance reduction [30:47–35:28]**: Hedging more frequently narrows the distribution of P&L outcomes by a factor proportional to √(hedge frequency), but does not change expected P&L. The tradeoff is between reducing variance and incurring direct costs (fees, slippage). Optimal frequency balances isolation of the vol edge against transaction costs.

- **Straddle pricing vs. vol for short-dated options [27:18–29:36]**: For options < 2 weeks to expiration, think in terms of straddle prices (absolute dollar moves) rather than vol, because disagreement on time decay dominates disagreement on vol. For options > 1 month, vol becomes the primary driver of P&L.

- **IV rank pitfall [20:30–21:45]**: IV rank is skewed by extreme vol spikes that remain in the lookback window for a full year. On 31 March 2026, SPY's IV rank showed 31% (cheap) while IV percentile showed 89% (expensive) due to an April 2025 spike at 43.7 vol. Use IV percentile for longer lookback periods to avoid this distortion.

- **Skew measurement consistency [36:58–40:50]**: Measuring skew as absolute vol points vs. percentage difference yields opposite conclusions about whether skew is expanding or contracting. Use percent skew when measuring by delta (e.g., 25-delta put vs. ATM); use absolute spread when measuring by moneyness (e.g., 90% strike vs. 110% strike). Mixing methods produces false signals.

- **Volatility forecasting is useful but not a primary edge [41:56–45:32]**: Implied vol is a strong forecaster of realized vol across all time horizons (7, 21, 63 days). GARCH and stochastic vol models add marginal value at longer horizons but complexity does not guarantee better forecasts. The real benefit is in the process of building and monitoring models, not in finding alpha through forecasting alone.

- **Liquidity-driven pricing and relative value [51:20–57:45]**: Start with liquid markets (SPY, SPX) to establish fair pricing for vol parameters (term structure, skew, IV/RV relationship). Then scan less-liquid names for deviations. Differences may reflect idiosyncratic risk (M&A, concentrated order flow) or mispricing. Pairs trades and relative-value trades exploit these gaps by laying off the parameter in a correlated liquid market.

- **COVID crisis example: wide markets and mark-to-market risk [01:36–03:57]**: During March 2020, liquidity dried up and bid-ask spreads exploded. A long put position on a defensive asset skyrocketed in value (both delta and mark), creating a windfall but also a liquidity trap. Monetizing required watching every small trade flow to infer where market makers were willing to transact, since mid-market marks were useless.

- **Electronic eyes and vol-space order submission [05:01–09:17]**: Market makers submit bids and offers in vol space, not price space, so the machine translates underlying price moves into option price moves. Showing size reveals your willingness to trade at a price; strategic order sizing (e.g., willing to sell large size at 5.10 but only small size at 5.50) hides your true edge and prevents adverse selection.

## Notable quotes

> "Your P&L due to your options position is driven by gamma, then most of your option P&L is going to be a function of squared returns. That's the variance component to this."

> "The more you hedge, the less variance there is around the edge. The tradeoff is that in the real world there are hedging costs. You still expect to make two vol points regardless of how often you hedge. It's just that you're narrowing the error around those two vol points."

> "Start with what's liquid, decide what would be abnormal and then you start to look in the marketplace for what's abnormal, that is to me a good place to start approaching a market if you're looking trying to look for an advantage."

## Candidate wiki links

**concepts:** [[implied-volatility]], [[realized-volatility]], [[volatility-risk-premium]], [[gamma]], [[theta]], [[delta-hedging]], [[variance]], [[hedging-frequency]], [[volatility-term-structure]], [[volatility-smile]], [[skew]], [[iv-rank]], [[implied-volatility-percentile]], [[delta-neutral]], [[vega]], [[straddle]], [[market-microstructure]], [[liquidity]], [[order-flow]], [[relative-value]], [[pairs-trade]], [[volatility-forecasting]], [[garch]], [[stochastic-volatility]], [[mean-reversion]], [[moneyness]], [[market-efficiency]], [[slippage]], [[bid-ask-spread]]

**strategies:** [[delta-neutral]], [[long-straddle]], [[short-straddle]], [[pairs-trade]], [[relative-value-trade]], [[volatility-trading]], [[delta-hedging]]

**securities:** [[spy]], [[spx]], [[fcoj]]

**people:** [[eric]]

## Regime / context

Recorded 29 November 2026. Discussion reflects market conditions in late 2026, with elevated implied volatility across equities due to recent market stress. References to historical data span 2007–2026 (SPY straddle analysis), 2010–2026 (volatility forecasting horse race), and specific events including COVID-19 (March 2020) and April 2025 vol spike in SPY. The episode is part of the ongoing *Options Trench* series and precedes a planned follow-up on "volmageddon" and tail-risk forecasting limits.

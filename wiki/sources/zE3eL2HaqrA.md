---
type: source
title: "Measuring Fills and Slippage in Option Strategy Testing"
video_id: zE3eL2HaqrA
url: https://www.youtube.com/watch?v=zE3eL2HaqrA
date: 2026-11-29
series: options-trench
format: [education, analysis]
experts: [eric]
mentions: []
securities: [spx]
concepts: [stop-loss, stop-market, stop-limit, slippage, bid-ask-spread, execution, fill-quality, volatility-clustering, time-and-sales, phantom-fills, liquidity, stress-testing, availability-bias, synthetic-data, sharpe-ratio, drawdown, market-microstructure, order-types, risk-management, position-management]
strategies: [short-put, short-put-spread, stop-market, stop-limit, risk-management, defined-risk]
saga: null
part: null
confidence: high
---

# Measuring Fills and Slippage in Option Strategy Testing

## Summary

This session explores the practical pitfalls of modeling stop-loss fills in backtested option strategies, particularly for short premium approaches. Eric demonstrates why synthetic fill assumptions (especially those based on limited data) diverge sharply from live market reality, and provides a framework for stress-testing fills across different market regimes using time-and-sales data and bid-ask spread analysis.

## Key takeaways

- **Stop-loss mechanics vs. theory** [13:58–16:38]: A stop-loss functions as a "free vertical" in theory, but in practice introduces execution risk. Stop-market orders guarantee immediacy but accept whatever fill is available; stop-limit orders sacrifice immediacy to target a price, risking no fill if the market moves against you.

- **The variance-reduction red flag** [24:13–27:29]: Backtests showing large variance reduction from stops are suspicious. This often reflects synthetic fill assumptions (availability bias) rather than live market behavior. Responsible strategy validation requires actual time-and-sales data, not modeled spreads.

- **Phantom fills and option-value triggers** [37:27–38:43]: Using option values as stop triggers is dangerous because modeled option prices can diverge from market reality. A stop triggered at the ask may not trigger at the mid, creating phantom fills that don't reflect actual market conditions.

- **Stress-period fill degradation** [41:11–42:28]: Analysis of 51,000 SPX 15-minute periods (Nov 18–26) shows that ~15% of the time (roughly when VIX > 25), bid-ask spreads widen dramatically and fills degrade. A simple average-fill assumption misses this tail entirely.

- **Blended vs. conservative fill modeling** [48:57–50:12]: Rather than assuming mid-price fills, use event-weighted means (historical frequency of stress periods) or stress-adjusted percentiles (e.g., 90th percentile + buffer). For a 20-delta put at 0 DTE, slippage ranges from 12 to 19 cents depending on the model.

- **Time-and-sales as ground truth** [50:12–52:48]: Time-and-sales data reveals actual transaction prices vs. mid, showing swings of ±20 cents within seconds on single legs. Multi-leg spreads amplify this. Use TNS to calibrate realistic fill ranges and cluster behavior.

- **Gap risk and tenor dependency** [47:44–48:57]: Stops are exposed to overnight and weekend gaps. 0 DTE strategies ignore gap risk; 1 DTE+ strategies must account for it. Volatility clustering means stops often trigger together, concentrating execution risk.

- **Cost sensitivity of systematic strategies** [45:06–46:09]: Small-edge strategies are highly cost-sensitive. Modeling fills conservatively (e.g., at stressed percentiles) may eliminate apparent edge, but this is honest—it reveals whether the strategy is truly profitable after real costs.

## Notable quotes

> "A stop is a free vertical. If you wanted to guarantee your put can't lose more than a certain amount, the only way you can guarantee that is by buying the wing. That's it."

> "I would be highly dubious of anything that is massively changed by stops. Period."

> "The right way is simple. The right way is get the data. That's the right way. Right from the jump, get actual time and sales data, as much of it as you can, so that you can model things."

## Candidate wiki links

**concepts:**
[[stop-loss]], [[stop-market]], [[stop-limit]], [[slippage]], [[bid-ask-spread]], [[execution]], [[fill-quality]], [[volatility-clustering]], [[time-and-sales]], [[phantom-fills]], [[liquidity]], [[stress-testing]], [[availability-bias]], [[synthetic-data]], [[sharpe-ratio]], [[drawdown]], [[market-microstructure]], [[order-types]], [[risk-management]], [[position-management]], [[gap-risk]], [[cost-sensitivity]]

**strategies:**
[[short-put]], [[short-put-spread]], [[defined-risk]], [[risk-management]]

**securities:**
[[spx]]

## Regime / context

Recorded 2026-11-29 (Saturday). Data examples drawn from SPX options expiring 30 Nov, observed 27 Nov (stress period with elevated VIX). The analysis reflects late-November 2026 market microstructure; bid-ask dynamics and volatility clustering patterns are regime-dependent and should be recalibrated for different market conditions and underlyings.

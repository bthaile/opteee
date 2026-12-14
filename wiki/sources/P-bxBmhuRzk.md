---
type: source
title: "23/5 Markets, NVDA, and Whatever Else | Outlier Trader Hangout"
video_id: P-bxBmhuRzk
url: "https://www.youtube.com/watch?v=P-bxBmhuRzk"
date: "2026-12-08"
series: none
format: [education, live]
experts: [eric]
mentions: [andrew-mack]
securities: [nvda, ibit, tqqq, qqq, spy]
concepts: [black-scholes-merton, straddle, implied-volatility, realized-volatility, delta, vega, gamma, theta, at-the-money, options-pricing, volatility-risk-premium, greek-attribution, vertical-spread, put-spread, delta-hedging, gamma-scalping, time-decay, vol-crush, iv-percentile, unusual-options-activity, vwks, information-asymmetry, position-sizing, thesis-development, risk-management, market-structure, extended-hours-trading]
strategies: [long-straddle, short-straddle, vertical-spread, put-spread, covered-call, ratio-call-diagonal, long-premium, short-premium, delta-neutral, gamma-scalping]
saga: none
part: null
confidence: high
---

# 23/5 Markets, NVDA, and Whatever Else | Outlier Trader Hangout

## Summary

A live hangout covering foundational options pricing via Black-Scholes-Merton, the implications of the new 23/5 market structure on trading mechanics and risk premia, and a detailed Greeks attribution analysis of Bitcoin (IBIT) volatility moves. The session emphasizes thesis development, volatility perspective, and the critical relationship between delta, vega, and gamma across different time horizons.

## Key takeaways

### Foundational concepts
- **ATM straddle pricing formula** [15:00–20:40]: Approximate cost = 0.8 × spot price × IV × √(DTE/365). For spot $100, IV 20%, 30 DTE: ~$4.59. This requires understanding Black-Scholes-Merton as a differential equation to isolate pricing relationships.
- **Long vol without gamma scalping or early exit fails** [23:48–27:52]: A trader buying a straddle at 20% IV, realizing 35% vol, but holding to expiration at spot $101 realizes a loss despite favorable realized vol. Terminal price displacement was insufficient to recover premium—the correct answer to the second question. This illustrates why long vol strategies require either active gamma scalping or profit-taking discipline.
- **Thesis + volatility perspective = position design** [28:07–29:10]: Every options trade implicitly bets on both direction and volatility. If you have no volatility opinion, you must scrub that risk via verticals, longer-dated strikes, or delta-one equivalents.

### Market structure & 23/5 transition
- **23/5 is not the endpoint** [31:10–34:08]: The shift from 9:30–4:00 core hours to 4:00 a.m.–9:30 a.m., 9:30–4:00 p.m., 4:00–8:00 p.m., then 9:00 p.m.–4:00 a.m. overnight represents assimilation with crypto, perps, and prediction markets. Overnight volume doubled year-over-year to ~0.8% of total (Q2 2026), up from 0.1% in 2021.
- **Liquidity provision dictates everything** [33:35–34:35]: Blue Ocean commands ~85% of overnight volume, mostly foreign investors. Natural pockets of liquidity will expand; this is a progression toward 24/7 markets.
- **Implications for known profit mechanisms** [35:34–37:03]: Earnings moves, overnight VRP, and multi-day risk premia will materially change. Limit-up/limit-down bands widen to 20% overnight (vs. 2–4% daytime), increasing tail risk. Levered ETF daily rebalancing mechanics may shift to include overnight segments.

### Greeks attribution & IBIT case study
- **Isolate delta and vega impacts separately** [01:06:57–01:08:54]: For IBIT 7-DTE ATM call: spot down $0.59, 7-day vol 108.9→84.6, 30-day vol 88.3→72.4. Delta P&L ~–$0.28 (–23% of premium); vega P&L ~–$0.34 (–28% of premium). Vega dominates.
- **Front-end vol is hyperbolic; back-end is flatter** [01:15:02–01:16:04]: 7-DTE vega impact (0.014 per handle) is proportionally larger relative to premium than 30-DTE (0.031 per handle) because time value dilutes the percentage move. If you want to isolate direction without vol sensitivity, go further out in time or use a vertical.
- **Directional bet + no vol opinion = vertical** [01:17:03–01:24:36]: Buy 25/24 put spread (1-wide): net vega ≈ flat. Only bet is IBIT below 24 at expiration. Buy 25/20 put spread (5-wide): long 0.014 vega. If vol moves against you intraday, mark-to-market loss, but if your thesis is "below 20 at expiration," interim P&L noise doesn't matter—similar to selling a covered call.
- **Liquidity constraints on leaps vs. delta-one** [01:26:13–01:27:20]: Leaps offer leverage and gamma but introduce vol and timing risk. Delta-one is simpler but unleveraged. In small/mid-cap momentum, liquidity is the limiting factor; worse liquidity on exit (especially if vol spikes) can be ugly.

### Unusual options activity & VWKS
- **VWKS (volume-weighted skew) research** [51:53–56:37]: Predicts forward returns over days to ~1 week, strongest in high-information-asymmetry (illiquid) names. Rises ahead of positive news, falls ahead of negative news—artifact of informed positioning. Conditional on information ratio; worth researching alongside other unusual options activity signals (concentration, velocity, call/put disparity).

## Notable quotes

> "The reason why the intuitive understanding in general in trading is useful is because it makes you faster at decision making. But there's no world in our trading where you really need to be faster." [12:15–12:43]

> "If you buy that straddle and from the onset of the straddle, you know you're not going to do anything... you are not simply making the bet of implied versus realized vol. The other subtext to the bet that you're making is this exact gap, the fact that you actually care a lot about the terminal price." [28:19–28:41]

> "If I have no perspective on vol, what we can arrive at based on this whole soliloquy is going far out in time and being at the money isn't enough." [21:02–21:28]

## Candidate wiki links

### Concepts
[[black-scholes-merton]], [[straddle]], [[implied-volatility]], [[realized-volatility]], [[delta]], [[vega]], [[gamma]], [[theta]], [[at-the-money]], [[options-pricing]], [[volatility-risk-premium]], [[greek-attribution]], [[vertical-spread]], [[put-spread]], [[delta-hedging]], [[gamma-scalping]], [[time-decay]], [[vol-crush]], [[iv-percentile]], [[unusual-options-activity]], [[vwks]], [[information-asymmetry]], [[position-sizing]], [[thesis-development]], [[risk-management]], [[extended-hours-trading]], [[overnight-risk-premium]], [[limit-up-limit-down]], [[tail-risk]], [[leveraged-etf-mechanics]]

### Strategies
[[long-straddle]], [[short-straddle]], [[vertical-spread]], [[put-spread]], [[covered-call]], [[ratio-call-diagonal]], [[long-premium]], [[short-premium]], [[delta-neutral]], [[gamma-scalping]]

### Securities
[[nvda]], [[ibit]], [[tqqq]], [[qqq]], [[spy]]

### People
[[andrew-mack]]

## Regime / context

**Date:** 2026-12-08 (Monday hangout; Saturday was GameStop live stream)

**Market regime:** Elevated volatility environment; IBIT (Bitcoin) in extreme vol regime (IV percentile 99 as of recent data). TQQQ covered strangle fully closed as of Friday/Monday. NVDA long call position (ratio call diagonal) maintained. Market transitioning to 23/5 structure with expanding overnight trading.

**Structural note:** This session introduces the Outlier Trading Basic School (OTBS), formally launching later in the week, with cohort-based work beginning January 2027. The Greeks attribution analysis and thesis-development framework are foundational to that curriculum.

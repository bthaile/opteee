---
type: source
title: "How to Calculate the Expected Move of a Stock Using the Straddle"
video_id: afmNlGw2utg
url: https://www.youtube.com/watch?v=afmNlGw2utg
date: 2026-11-22
series: options-trench
format: [education, strategy-breakdown]
experts: [eric]
mentions: []
securities: [spy, aapl, msft, xom, jnj, nvda, jpm]
concepts: [expected-move, straddle, implied-volatility, volatility, mean-absolute-deviation, standard-deviation, variance-risk-premium, volatility-term-structure, fat-tails, delta, probability-of-touch, moneyness, at-the-money, break-even, payoff-diagram, realized-volatility, historical-volatility, index-vs-constituents, earnings-volatility, containment-curve]
strategies: [long-straddle, short-straddle, straddle, position-sizing, risk-management, delta-selection]
saga: none
part: null
confidence: high
---

# How to Calculate the Expected Move of a Stock Using the Straddle

## Summary

Expected move is the market's pricing of potential price spread from today to option expiration, derived from the at-the-money straddle. It represents a symmetric band around current price and reflects implied volatility; the straddle width approximates 0.8× one standard deviation due to the statistical relationship between mean absolute deviation and standard deviation. Understanding expected move allows traders to normalize price movements across securities, evaluate earnings volatility, calibrate stop-loss placement, and assess whether implied volatility is rich or cheap relative to realized outcomes.

## Key takeaways

- **Expected move definition** [00:00–01:08]: The straddle is the market's view of potential price spread (not directional), showing how much the market expects a stock to move either direction by expiration. Two identically-priced stocks can have vastly different straddle widths due to volatility differences.

- **Straddle payoff mechanics** [02:38–03:57]: Straddle buyers profit if price moves beyond break-evens (strike ± debit paid); sellers profit if price stays within the band. Buyers may speculate on a move or hedge; sellers provide volatility insurance. This asymmetry creates variance risk premium.

- **Mathematical formula** [05:19–06:46]: Expected move (one standard deviation) = spot price × annualized vol × √(days to expiration / 365). The square-root-of-time scaling reflects how variances add (linearly) while moves do not.

- **Mean absolute deviation vs. standard deviation** [09:12–10:39]: Straddle prices the mean absolute deviation (MAD), which is ~0.8× a one standard deviation move. This 0.8 constant (precisely 0.797…) is not random but derives from the statistical relationship √(2/π). Empirically holds across 7-, 30-, and 60-day terms (0.808–0.812).

- **Extracting expected move from options chain** [07:53–08:00]: Use the mid (not bid/ask) of the ATM straddle, divide by spot price, then divide by 0.8 (or multiply by 1.25). Most brokers also display expected move directly.

- **Index vs. individual stock containment** [13:31–15:01]: SPY stays within the straddle ~61% of the time; individual names (AAPL ~51%, MSFT ~59%, XOM ~58%, JNJ ~61%) show wider variation. Indices carry larger premium due to hedging demand; single names often priced fairly. Fat tails in individual stocks explain the difference.

- **Variance risk premium empirically** [04:19–05:19]: SPY straddle mean price is 3.75%, realized move is 3.47%; 61% of windows stay within the band. Realized beats straddle ~39% of the time, confirming selling straddles is not free money.

- **Earnings move isolation** [17:48–19:06]: Back out the earnings-specific move by comparing front and back expirations. Front expiration straddle includes earnings day plus regular days; subtract the regular-day contribution to isolate earnings volatility.

- **Normalizing moves across securities** [19:06–20:32]: A 5% move in JNJ (0.84× expected move) is larger relative to expectation than a 5% move in NVDA (0.6× expected move). Use expected move units to standardize comparisons; delta achieves the same normalization automatically.

- **Stop-loss calibration** [20:32–21:52]: A stop at half an expected move has ~63% probability of being hit. Use expected move units to set stops with known statistical likelihood, avoiding arbitrary percentage-based stops.

- **Creating expected move units** [21:52–23:00]: (Straddle price / spot price) / 0.8 = expected move %. Divide any price move by this unit to see how many "expected moves" occurred. Avoid using incorrect multipliers (0.75, 0.85); 0.8 is the statistically justified constant.

## Notable quotes

> "The straddle is a good view of what the market is pricing in with respect to volatility. How much do we think this thing is likely to move?"

> "The mean absolute deviation, which is what the straddle is primarily looking at, is volatility times the square root of 2 over pi."

> "The band holds more often than it should, and the price move is a little too big sometimes."

## Candidate wiki links

**concepts:**
[[expected-move]], [[straddle]], [[implied-volatility]], [[volatility]], [[mean-absolute-deviation]], [[standard-deviation]], [[variance-risk-premium]], [[at-the-money]], [[break-even]], [[realized-volatility]], [[fat-tails]], [[delta]], [[probability-of-touch]], [[earnings-volatility]], [[volatility-term-structure]]

**strategies:**
[[long-straddle]], [[short-straddle]], [[position-sizing]], [[risk-management]], [[delta-selection]]

**securities:**
[[spy]], [[aapl]], [[msft]], [[xom]], [[jnj]], [[nvda]], [[jpm]]

**people:**
(none featured or substantially discussed)

## Regime / context

Recorded 2026-11-22. Analysis spans historical data from 2007–2026 using 30-day options as the primary term. Empirical relationships (0.8 constant, 61% SPY containment, variance risk premium) are robust across this period and multiple expiration terms (7-, 30-, 60-day). Individual stock behavior differs materially from index behavior due to idiosyncratic tail risk; traders should calibrate expectations accordingly.

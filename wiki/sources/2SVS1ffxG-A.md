---
type: source
title: "Trader AARs: Analysis | Outlier Pro Skill Development"
video_id: 2SVS1ffxG-A
url: "https://www.youtube.com/watch?v=2SVS1ffxG-A"
date: "2026-12-05"
series: beginner-lab
format: [education, live]
experts: [eric]
mentions: []
securities: [spx, tqqq, spy]
concepts: [after-action-review, trade-plan, position-sizing, risk-management, expectancy, win-rate, drawdown, portfolio-management, trade-log, statistical-significance, sample-size, losing-runs, concentration, correlation, diversification, rebalancing, market-conditions]
strategies: [short-premium, covered-strangle, bull-put-spread, portfolio-first, risk-budgeting]
saga: null
part: null
confidence: high
---

# Trader AARs: Analysis | Outlier Pro Skill Development

## Summary

This session builds on foundational AAR (after-action review) concepts by walking through multi-level analysis: trade-level, strategy-level, and portfolio-level. Eric demonstrates how to contextualize individual losses, detect shifts in edge through statistical slicing, and use portfolio-wide metrics to inform rebalancing decisions. The core message: losing trades are normal; the job is to distinguish operational failures from probabilistic outcomes and adjust accordingly.

## Key takeaways

### Trade-level analysis
- **Entry/structure/sizing/management checklist** [04:06–05:23]: Verify that each trade executed according to plan—entry time, structure, position size within budget, management rules, exit protocol. This applies equally to systematic and discretionary traders.
- **Contextualization against history** [07:49–09:03]: A single loss doesn't invalidate a thesis. Compare the loss to historical precedent (e.g., overnight earnings effect, FOMC volatility). Ask: does this fall within the realm of normal possibility?
- **Path analysis and underwater trades** [10:05–11:27]: Track the worst mark-to-market during a trade's life. Finding that 15% of winners were down the full credit and 39% of losers were up half the credit suggests that intraday mark-to-market is a poor signal for intervention.

### Strategy-level analysis
- **Year-over-year expectancy tracking** [21:05–23:52]: Monitor win rate, average win, average loss, and expectancy across periods. A declining expectancy trend requires investigation: is it a real edge erosion or a temporary regime shift? Blend quantitative data with discretionary judgment.
- **Sample size and convergence** [26:43–28:00]: Small samples (4 trades, one month) show wide win-rate ranges (50–100%). Larger samples (quarters, years) converge on true win rate (~83% in the example). Watch the rate of change in win/loss rates to gauge when a sample is large enough.
- **Rolling performance and watch thresholds** [28:00–29:33]: Compare recent trades (e.g., last 26) against the strategy's own history. If the recent run sits in a range you've seen before but lower, flag it for closer monitoring. Triage your attention based on where things sit relative to historical bounds.
- **Losing-run probability** [29:33–30:48]: Calculate the expected frequency of consecutive losses. Three losses in a row is a yellow flag; four or more is a red flag. Use this to detect regime breaks.
- **Concentration and P&L drivers** [32:10–33:33]: Identify how many trades drive the bulk of P&L. In the example, one loss wipes out ~four wins. This informs your decision-making when facing a losing streak.

### Strategy-level slicing
- **Premium-relative metrics** [33:33–35:04]: Divide P&L by premium collected (not capital at risk) to avoid misleading snapshots. This reveals whether you're taking asymmetric risk in low-vol environments.
- **Quarterly and vol-regime slicing** [35:04–36:35]: Break down performance by quarter, vol regime, or other conditions. If P&L per $100 of credit flips negative, it signals a need to adjust entries, sizing, or structure.

### Portfolio-level analysis
- **Sleeve contribution and correlation** [37:57–40:52]: Track which sleeves drive performance in different periods. Measure correlation during drawdowns to identify whether diversification is real or illusory. Use this to decide on rebalancing.
- **Drawdown context** [40:52–45:14]: Compare current drawdown depth and duration against historical record. A 12% drawdown over 150 days may be normal if the record shows deeper, longer drawdowns. This informs whether to make operational changes.
- **Risk concentration** [42:20–43:54]: Monitor total risk per trade as a percentage of book. As one sleeve grows, it may dominate portfolio risk. Rebalancing codifies a decision rule to manage this.

### Integration and next steps
- **Homework and community review** [02:53–03:06], [46:56–48:16]: Conduct your own AAR on recent trades/strategies. Post findings in Discord before session three; Eric will integrate community observations into the next skill-dev segment.
- **Trade-log tooling** [14:21–21:05]: A well-designed trade log auto-imports broker data, auto-tags strategies, and surfaces key metrics (rolling performance, losing runs, concentration). Manual entry is viable but scales poorly with strategy count.

## Notable quotes

> "Your job as a trader isn't to sit there and fuck around with if the 21-day EMA is better than the 19-day EMA. The stuff that matters as a trader is your ability to synthesize information and make good decisions, good judgment calls." [24:58]

> "This is where you have to blend quantitative analysis that you see here with discretionary analysis. This is the actual job as a trader." [24:58]

## Candidate wiki links

**concepts:**
[[after-action-review]], [[trade-plan]], [[position-sizing]], [[risk-management]], [[expectancy]], [[win-rate]], [[drawdown]], [[portfolio-management]], [[trade-log]], [[statistical-significance]], [[sample-size]], [[losing-runs]], [[concentration]], [[correlation]], [[diversification]], [[rebalancing]], [[market-conditions]], [[premium]], [[capital-at-risk]], [[vol-regime]], [[asymmetric-risk]], [[edge]], [[regime-shift]], [[operational-constraints]], [[slippage]], [[spread-cost]]

**strategies:**
[[short-premium]], [[covered-strangle]], [[bull-put-spread]], [[portfolio-first]], [[risk-budgeting]], [[delta-selection]]

**securities:**
[[spx]], [[tqqq]], [[spy]]

**people:**
[[eric]]

## Regime / context

Recorded 2026-12-05 during the end-of-year trading period, when AARs are most timely. The OTAP (Outlier Trading community portfolio) comprises three sleeves: TQQQs (leveraged Nasdaq), SPX weekend (short premium), and Force Flow (non-correlated). Recent observations include a negative $27 per spread on the SPX weekend sleeve and weekend geopolitical volatility impacting performance. A rebalancing protocol was instituted to manage concentration risk (weekend sleeve had grown to 64% of book risk). The portfolio is currently down ~12% from its June 30 high, within historical drawdown bounds.

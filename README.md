# FruitTradeCalc — Liquidity-Weighted Multi-Item Barter Valuation Model

In player-driven [virtual economies](https://en.wikipedia.org/wiki/Virtual_economy) without an open currency auction house, naive sum-of-prices trade calculators fail whenever one trader stacks four low-demand "filler" items to match the nominal price of one scarce, high-liquidity mythic item.

## 1. Liquidity-Adjusted Effective Value Formula

Instead of summing raw sticker prices linearly, apply a [weighted arithmetic mean](https://en.wikipedia.org/wiki/Weighted_arithmetic_mean) discount factor based on each item's market demand tier (`d_i in [0.6, 1.15]`):

```text
EffectiveOfferValue = sum_i ( MarketValue_i * DemandLiquidityWeight_i )
ConsolidationPenalty = 1 - 0.04 * max(0, ItemCount - 1)   // downgrading 1 top item into 4 smaller items
FairnessRatio = OfferB_Effective / OfferA_Effective
```

- **Ratio `0.93 – 1.07`:** Fair trade window.
- **Consolidation Rule:** Trading 1 high-demand anchor item for 4 mid-tier items should require a `10–15%` overpay from the multi-item side to offset resale friction.

## 2. Live Side-by-Side Trade Comparisons

Players benchmarking multi-fruit offers and liquidity demand shifts in real time can inspect [Blox Fruits trade comparisons](https://fruittradecalc.org/compare) at **fruittradecalc.org**.

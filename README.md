# Gate.io Spot Grid: Is the Bot Free, What Do the Fees Really Cost, and How Should You Set the Range? (Worked Example + Parameter Checklist)

Gate's spot grid bot costs nothing to run. You pay a trading fee on each fill, and that fee decides whether the strategy works at all. On BTC/USDT, ETH/USDT and ETH/BTC, spot grid and infinite grid orders are charged **0.05% per side**, down from 0.2% in a change Gate announced on 1 December 2023. Standard spot trading at VIP 0 is **0.100% per side**. On a tight grid, the halved fee is the entire margin.

What follows covers the bot lineup, the fee numbers with their dates, an arithmetic example of grid profit against round-trip cost, the parameter rules the interface enforces, and the cases where you should leave the bot switched off.

> **For most readers:** a small spot grid on BTC/USDT or ETH/USDT, the pairs with the 0.05% rate, with grid spacing of at least 0.5% instead of the 0.1% the form will happily accept. 👉 [Open a Gate account and start a spot grid](https://bit.ly/GateVIP)

## The bot lineup: where spot grid sits

Gate runs a dozen bots under Trading Bots. Only one of them is long-only spot, and that constraint drives everything else about how it behaves.

| Bot | What it trades | Suits | Main constraint | Start |
| --- | --- | --- | --- | --- |
| Spot Grid | Spot pairs, long only | Range-bound BTC/ETH pairs | No downside protection; idles below the lower bound | [Create](https://www.gate.com/strategybot/create-a-strategy?ref=BVgVBl9c) |
| Futures Grid | Perpetual contracts | Ranges you want to trade short, or with leverage | Margin, funding payments, liquidation price | [Create](https://www.gate.com/strategybot/create-a-strategy?ref=BVgVBl9c) |
| Infinite Grid | Spot or futures, no fixed upper bound | Trends you expect to continue | Fewer defined exits; parameters matter more | [Create](https://www.gate.com/strategybot/create-a-strategy?ref=BVgVBl9c) |
| Spot / Futures Martingale | Spot or perpetual | Adding into a drop, exiting on a bounce | Position size grows against you fast | [Create](https://www.gate.com/strategybot/create-a-strategy?ref=BVgVBl9c) |
| Smart Rebalance | Multi-asset basket | Keeping target weights | Rebalances, doesn't generate range income | [Create](https://www.gate.com/strategybot/create-a-strategy?ref=BVgVBl9c) |
| Spot-Futures Arbitrage | Spot plus perpetual | Funding-rate and basis capture | Basis and funding can move against you | [Create](https://www.gate.com/strategybot/create-a-strategy?ref=BVgVBl9c) |
| Signal / CTA / Custom | Rule-based strategies | Traders with a written rule set | You supply the logic, including its flaws | [Create](https://www.gate.com/strategybot/create-a-strategy?ref=BVgVBl9c) |

Availability varies by product and by jurisdiction, so your dashboard may show fewer entries than this list.

## The fees, with dates

Gate doesn't sell the bot. There's no subscription, no paid tier, no per-strategy charge. Costs appear when an order fills, plus the chain fee when you withdraw and nothing when you deposit.

| Item | Rate | Detail |
| --- | --- | --- |
| Spot Grid and Infinite Grid, BTC/USDT, ETH/USDT, ETH/BTC | **0.05% per side** | Cut from 0.2%, a 75% reduction, announced 1 Dec 2023 |
| Standard spot, VIP 0 | 0.100% maker and taker | Gate's spot fee guide, updated Sep 2026 |
| Standard spot, VIP 5 | 0.090% maker / 0.095% taker | Same guide |
| Standard spot, VIP 9 | 0.070% maker / 0.075% taker | Same guide |
| Perpetual futures, VIP 0 taker | 0.050% | Fee structure effective 9 Apr 2026 |
| GT fee deduction | Extra discount where enabled | Applies to the standard rate, not a separate grid rate |

Two things follow. The 0.05% rate is pair-specific: a grid on SOL/USDT or any other pair is charged your account's standard spot rate. And Gate reset its global spot and futures fee structure on 9 April 2026, so the tier you're in today is worth checking before you size a grid.

## The arithmetic that decides everything

Grid profit comes from spacing, and fees are charged per side. Compare the two on a concrete setup.

BTC at 100,000. Range 95,000 to 105,000, 100 arithmetic grids. Each step is 10,000 ÷ 100 = 100 USD, roughly 0.1% of price. A buy fills at 99,000 and the matching sell sits at 99,100. Gross profit on that completed pair of fills is 100 ÷ 99,000 = **0.101%** of the money committed to that grid.

At the standard VIP 0 spot rate of 0.1% per side, the round trip costs **0.2%**. Net result: about **-0.099%** per completed cycle. The grid loses money every time it finishes a loop.

At the 0.05% grid rate, the round trip costs **0.1%**. Net result: about **+0.001%**. Positive on paper, indistinguishable from zero after rounding.

Gate's help pages state that the bot only opens an order when the grid profit exceeds the fee. Treat that as a per-order filter rather than a promise about the cycle: with 0.101% gross against 0.2% round-trip cost, both fills are individually acceptable to the bot and the pair still ends in the red.

The practical conclusion is about spacing. With the discounted rate, a round trip needs spacing well above 0.1% to leave anything behind. Push spacing to 0.5% on the same pair and the gross per cycle is roughly 0.5%, the discounted round trip about 0.1%, and the net near 0.4%. You get that by using fewer, wider grids across the same range, and by accepting that fills arrive less often. These figures are estimates from public rates, not a backtest; your fills, slippage and tier will move them.

👉 [Start a spot grid on BTC/USDT at the 0.05% rate](https://www.gate.com/strategybot/create-a-strategy?ref=BVgVBl9c)

## Setting up a Gate.io spot grid, parameter by parameter

The flow differs slightly between web and app, and the parameters are identical.

1. **Open the creation page.** Web: Bots → Bot Pool → Create a Bot → Recommend → Spot Grid → Create a Bot. App: More → Financial → Bots → Create → Spot Grid.
2. **Pick the pair first.** BTC/USDT or ETH/USDT if you want the 0.05% rate. Liquidity matters more than volatility for a first grid.
3. **Choose Auto or Customize.** Auto fills the AI-recommended parameters; Customize gives you the fields below.
4. **Lower price limit.** The lowest buy level. Below it, no more buys. It can't be used as a sell level.
5. **Upper price limit.** The highest sell level. Above it, no more sells.
6. **Grid quantity.** Gate's documentation disagrees with itself here: the version updated in April 2026 gives a range of 2 to 200, while a 2020 version says 2 to 1000. The creation page shows the cap that actually applies to your pair.
7. **Arithmetic or geometric spacing.** Arithmetic gives equal dollar gaps. Geometric gives equal percentage gaps, which behaves more consistently when the range is wide relative to price.
8. **Quantity per grid, plus optional increment.** The increment scales order size by level or proportionally. Base 1 with an increment of 2 means 1 unit on the first grid, 3 on the second, 5 on the third.
9. **Advanced fields, with fixed relationships.** Trigger price must sit below the current market price and inside your range; the bot stays dormant until price touches it. Stop-loss must be below the lower limit. Take-profit must be above the upper limit. The interface won't accept other combinations, because a stop inside the range would fight the grid.
10. **Settlement options.** "Sell base currency when it terminates" converts whatever inventory you hold into the quote currency at market when you stop the bot. HODL mode does the reverse, converting each grid payout into the base asset as it accrues. You can switch on both.
11. **Fund it and review the fee tier** before confirming.

The AI option, sometimes labelled Smart Grid, backtests the **past 7 days** of price data and returns an upper limit, a lower limit and a grid count. It's a fit to last week's volatility, which is why it can't be read as a forecast. Seven quiet days produce a narrow range that a single news candle breaks.

## Changing a running grid

Since an update on 29 February 2024, you can edit the parameters of a live spot grid and it continues running on the new settings. Two limits apply: editing is web-only, and grids created by copying someone else's strategy with a profit split have their parameters locked, because the author's share depends on those numbers.

## Spot grid or futures grid

|  | Spot grid | Futures grid |
| --- | --- | --- |
| Collateral | Spot balance | Perpetual margin |
| Direction | Long only | Long, short or neutral |
| Leverage | None | Configurable |
| Funding payments | None | Paid or received |
| Forced exit | None | Liquidation at an estimated price |
| Worst case | Holding a falling asset while the bot idles below the range | Liquidation |

A neutral futures grid opens no initial directional position; it places sells above the starting price and buys below. A strong trend in either direction produces floating loss before the grid earns anything, and leverage shortens the distance to the liquidation price shown at creation.

Rough selection rule: spot exposure with no leverage and tolerance for being stuck points to a spot grid. A view on a falling range, plus willingness to monitor margin, points to a futures grid. No directional view on a highly liquid pair points to a low-leverage neutral futures grid at small size.

## What actually ends a grid

- **Range breakout.** Price leaves your bounds, the bot stops placing orders on that side, and you keep whatever inventory it accumulated.
- **Inventory drawdown.** On spot, a falling market reduces the value of the base asset no matter how many grids filled.
- **Fee erosion.** The silent one, covered above. It doesn't announce itself; the bot just underperforms your expectation.
- **Funding payments.** Futures only, and most relevant to neutral grids holding a net position against a crowded market.
- **Liquidation.** Futures only, calculated from the largest position the grid could build.
- **Locked parameters.** Copied strategies with a profit share can't be edited mid-run.

Gate's own course material is blunt that a bot executes instructions and can't judge whether your reason for opening it still holds. If a 30% drawdown in the base asset would push you to close at the bottom, a spot grid on that asset is the wrong tool.

## Who shouldn't run one

Anyone hoping the bot will decide direction. It won't; it buys and sells inside the box you draw. Anyone who can't sit through a 30% drop in the asset they're gridding. And anyone at VIP 0 planning grids tighter than about 0.1% spacing on a pair without the discounted rate, where the arithmetic above turns each completed cycle into a small loss.

👉 [Read Gate's quant starter material before you fund a bot](https://www.gate.com/help/quants/essential_reading?ref=BVgVBl9c)

## Picking one

- You want BTC or ETH exposure and expect chop rather than a clean trend → spot grid on BTC/USDT or ETH/USDT, spacing 0.5% or wider, position small enough that a 30% drop doesn't force a sale.
- You want to trade a falling range and understand perpetuals → futures grid, with the estimated liquidation price checked before you confirm.
- You have no directional view on a liquid pair → low-leverage neutral futures grid, minimum size.

Two checks before you click create. Confirm your current spot fee tier, since the structure changed on 9 April 2026 and the tier decides whether a tight grid is viable. And confirm the grid cap shown on the creation page for your pair, because the published documentation gives two different numbers.

👉 [Sign up on Gate and set up your first spot grid](https://bit.ly/GateVIP)

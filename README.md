# NSQ_ESScalper — NinjaTrader 8 ES Futures Scalper

> A systematic scalper for the E-mini S&P 500 built for prop firm evaluations.  
> Documented at [nightshiftquant.com](https://nightshiftquant.com)

---

## Strategy overview

Three-layer entry system with hard risk controls:

| Layer | Logic |
|-------|-------|
| Session filter | 9:30–11:00 AM ET and 3:00–3:55 PM ET only |
| VWAP bias | Longs above VWAP, shorts below |
| Entry trigger | EMA(9) momentum + RSI(3) exhaustion cross |

## Risk parameters (defaults)

| Parameter | Default | Notes |
|-----------|---------|-------|
| Stop loss | 10 ticks | $125/contract on ES |
| Profit target | 6 ticks | Partial exit, then trail |
| Daily loss limit | $300 | Hard stop — prop firm safe |
| Max trades/day | 6 | Quality over frequency |

## Requirements

- NinjaTrader 8 (free for simulation)
- ES or MES futures data feed
- Basic C# knowledge to customize parameters

## Installation

1. Download `NSQ_ESScalper.cs`
2. In NinjaTrader: `New > Import NinjaScript`
3. Select the file and import
4. Add to a 3-min ES chart via `Strategies` panel
5. Run in **Simulation** first — always

## Backtest notes

Tested on 12 months of ES 3-min data with $5 round-trip commission.  
Profit factor ~1.45 | Win rate ~54% | Drawdown within Bulenox/Apex limits.

Past performance does not guarantee future results.

## Prop firm compatibility

Tested against Bulenox, Apex Trader Funding, and TopStep rule sets.  
See [nightshiftquant.com](https://nightshiftquant.com) for full prop firm comparison.

## Author

Healthcare professional + systematic trader building algos between hospital shifts in South Florida.  
📝 [nightshiftquant.com](https://nightshiftquant.com)

## Disclaimer

For educational purposes only. Trading futures involves substantial risk of loss.

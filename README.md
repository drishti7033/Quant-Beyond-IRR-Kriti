# Quant-Beyond-IRR
Systematic long-only equity strategy combining 12-1M momentum and 126-day low volatility factors on the NSE500 universe, with regime filtering and rank-buffer execution
## Overview

This project builds an algorithmic equity strategy on the NSE500 universe, aiming to:

- Generate consistent alpha
- Maintain low drawdowns
- Ensure real-world executability

The strategy integrates:

- Momentum (trend-following)
- Low Volatility (risk control)
- Regime filtering (market-aware allocation)
- Execution-aware portfolio construction

---

## Strategy Intuition

> Buy stocks that are going up — but only if they are stable.

- Momentum captures market trends  
- Low volatility filters risky spikes  
- Combined → high-quality trend exposure  

---

## Strategy Architecture

### 1. Universe Selection

- NSE500 stocks (~96% market cap coverage)
- Historical constituents used (avoids survivorship bias)
- ~903 total entities tracked

---

### 2. Liquidity Filter

- Metric: 21-day Average Daily Traded Value (ADTV)
- Remove bottom 50% illiquid stocks

Result:
- ~250 tradable stocks
- Reduced slippage and realistic execution

---

### 3. Factor Construction

#### Momentum (12–1 Month)

Momentum_t = Price(t-21) / Price(t-252) - 1

- Uses 12-month return
- Skips last 1 month to avoid short-term reversal

---

#### Volatility (126-Day)

Volatility_t = StdDev(returns t-126 to t) * sqrt(252)

- Measures stability of returns

---

### 4. Signal Normalization

- Cross-sectional Z-score normalization
- Use negative volatility (prefer low volatility stocks)

---

### 5. Composite Score

Score = 0.5 × Z_momentum + 0.5 × Z_volatility

- Equal weighting
- Prevents overfitting

---

## Portfolio Construction

### Stock Selection

- Rank all stocks by score
- Select top ~30 stocks

---

### Position Sizing

Weight = 1 / N

Benefits:
- Diversification
- Limits single-stock risk
- Stable allocation

---

### Rank Buffer (Key Innovation)

| Rule  | Threshold |
|-------|----------|
| Entry | Rank ≤ 20 |
| Hold  | Rank ≤ 40 |
| Exit  | Rank > 40 |

Impact:
- Reduces unnecessary trades
- Lowers turnover
- Improves net returns

---

## Regime Filter (Market Timing)

Uses NSE500 200-day Moving Average

| Market Condition | Action |
|----------------|-------|
| Bull (Price > MA200) | 100% invested |
| Bear (Price < MA200) | 50% cash |

Purpose:
- Reduce drawdowns
- Preserve capital

---

## Execution Model

### T+1 Execution

- Signals generated on Day T  
- Trades executed on Day T+1  

---

### Execution Price

Price = (O + H + L + C) / 4

---

### Transaction Costs

| Component | Cost |
|----------|------|
| STT | 0.10% |
| GST | 0.018% |
| Brokerage | 0.10% |
| Slippage | 0.05% |
| **Total (per side)** | **0.268%** |

- Round-trip cost: 0.536%

---

### Real-World Constraints

- Integer shares only
- Residual cash allowed
- Delisted stocks handled conservatively

---

## Rebalancing

- Frequency: Monthly (21 trading days)
- Avg stocks replaced: ~22.5% per rebalance

---

## Performance Summary (2011–2020)

| Metric | Strategy | NSE500 |
|-------|--------|--------|
| CAGR | 17.50% | 9.82% |
| Total Return | 310.58% | 127.21% |
| Volatility | 12.84% | 14.95% |
| Sharpe | 0.857 | 0.222 |
| Max Drawdown | -17.53% | -25.08% |

---

## Key Insights

- +7.68% annual alpha  
- Strong risk-adjusted returns  
- Lower drawdowns than benchmark  

---

## Regime Performance

| Regime | Strategy | Benchmark |
|--------|----------|----------|
| Bull | ~32% | ~19% |
| Bear | ~-12% | ~-16% |

---

## Limitations

- Underperforms in strong bull markets  
- 200-day MA reacts slowly  
- Still relatively high turnover  
- Requires accurate historical data  

---

## Backtest Details

- Period: Jan 2011 – Jan 2020  
- Rebalances: 105  
- Parameters: 6 total  

---

## Why This Works

- Momentum → captures trends  
- Low Volatility → reduces risk  
- Regime Filter → avoids crashes  
- Execution discipline → preserves alpha  

---

## Conclusion

Strong signals + disciplined execution = consistent outperformance

- Higher returns than benchmark  
- Lower drawdowns  
- Better risk-adjusted performance  

---

## References

- Jegadeesh & Titman (1993) — Momentum  
- Ang et al. (2006) — Low Volatility  
- Faber (2007) — 200-day MA  
- Asness et al. (2013) — Factor investing  

---

## Future Improvements

- Transaction cost optimization  
- Sector constraints  
- Add value/quality factors  
- Machine learning enhancements  
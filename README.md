# FIN554 Pairs Trading — Statistical Arbitrage on CRSP Universe

Graduate coursework project (FIN 554, UIUC, Fall 2024) implementing a cointegration-based pairs trading strategy on the full CRSP equity universe.

## Research Questions

1. **Hypothesis 1:** Do highly correlated stock pairs exhibit temporary price deviations that can be profitably traded via mean reversion?
2. **Hypothesis 2:** Does pairs trading profitability vary systematically across industries?

## Data

CRSP daily stock data (2010–2020) sourced from the Center for Research in Security Prices:

| Field | Description |
|-------|-------------|
| `PERMNO` | Unique security identifier |
| `PRC` | Daily closing price |
| `VOL` | Daily trading volume |
| `SICCD` | Standard Industrial Classification code |
| `DIVAMT` | Dividend amount (used for price adjustment) |

Universe filtered to the **top 5,000 securities** by average daily volume to focus on liquid, tradeable names.

## Methodology

### Pair Selection
- Compute cross-sectional price correlations across all securities in the universe
- Select pairs with correlation ρ > 0.9 (strong co-movement, likely driven by shared industry/macro factors)
- For Hypothesis 2: pairs selected within SIC industry groups to isolate industry effects

### Trading Signal
- Compute 20-day rolling mean and standard deviation of the price spread
- **Long** the spread when it exceeds +2σ above the rolling mean (expecting reversion down)
- **Short** the spread when it falls below −2σ (expecting reversion up)

### Risk & Cost Controls
| Parameter | Value |
|-----------|-------|
| Transaction cost | 0.1% per trade |
| Slippage | 0.05% per trade |
| Rolling window | 20 days |
| Signal threshold | ±2 standard deviations |

### Evaluation Metrics
- **Hypothesis 1:** Percentage of profitable pairs (cumulative return > 1) across 100 randomly sampled pairs
- **Hypothesis 2:** Sharpe ratio per industry; percentage of industries with positive Sharpe

## Benchmark

Yearly strategy returns compared against the **S&P 500** (via `^GSPC`) over 2010–2020 using annual open-to-close returns.

## Key Findings

- The majority of sampled pairs produce positive cumulative returns after transaction costs, supporting the mean-reversion hypothesis
- Industry-level Sharpe ratios vary substantially — certain SIC groups consistently outperform while others show near-zero or negative Sharpe, consistent with the hypothesis that macro/sector homogeneity drives pairs trading profitability
- Strategy underperforms the S&P 500 in strong bull-market years but shows relative resilience in high-volatility periods

## Limitations

1. **Correlation ≠ cointegration:** High Pearson correlation does not guarantee a stable long-run equilibrium. Proper pairs trading should use Engle-Granger or Johansen cointegration tests.
2. **Survivorship bias:** CRSP universe includes delisted stocks, but the volume filter may inadvertently skew toward survivors.
3. **Signal direction:** The code takes long positions when spread is *above* the upper band — this is the conventional short-the-spread signal; long/short labeling in the notebook should be interpreted carefully.
4. **Single pair per industry:** Randomly sampling one pair per industry introduces high variance in the industry-level Sharpe estimates.
5. **No position sizing:** Equal-weight positions ignore the volatility differential between the two legs.

## Structure

```
FIN554 Pairs Trading Project.ipynb   — full analysis notebook
README.md
```

## References

- Gatev, Goetzmann & Rouwenhorst (2006) — *Pairs Trading: Performance of a Relative Value Arbitrage Rule*
- Engle & Granger (1987) — *Co-integration and Error Correction*
- CRSP — Center for Research in Security Prices, University of Chicago

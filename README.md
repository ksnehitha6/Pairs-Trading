
# Pairs Trading: Coca-Cola vs Pepsi

## 1. Objective

- Understand pairs trading and statistical arbitrage.
- Estimate a hedge ratio using linear regression.
- Test cointegration between two stocks.
- Calculate spread and Z-score.
- Backtest a pairs trading strategy with transaction costs.

## 2. Dataset

- Stocks: Coca-Cola (KO) and PepsiCo (PEP).
- Data Source: Yahoo Finance.
- Historical Period: 2006–2025.
- Training Period: 2006–2020.
- Testing Period: 2021–2025.
- Observations: 5,031.
- Transaction Cost: 0.1% per leg at entry and exit.

## 3. Important Concepts

### Pairs Trading

A trading strategy that attempts to profit from temporary deviations in the historical relationship between two assets.

It involves buying one asset and shorting another.

### Statistical Arbitrage

A quantitative trading approach that uses statistical relationships to identify potential pricing inefficiencies.

Profitability is not guaranteed.

### Hedge Ratio

Determines the relative quantities of two assets used in a pair trade.

Hedge Ratio = Covariance(KO, PEP) / Variance(PEP)

Our hedge ratio was 0.3641.

In our model, one adjusted-price unit of KO was paired with 0.3641 units of PEP.

### Intercept

The constant component of a linear regression relationship.

Intercept = Mean(KO) - Hedge Ratio × Mean(PEP)

Our intercept was 3.6231.

### Cointegration

A statistical property where a combination of two nonstationary price series has a stationary relationship.

It provides evidence that price deviations may return toward a long-term equilibrium.

Correlation and cointegration are not the same.

Correlation measures co-movement.

Cointegration tests for a stable long-term statistical relationship.

### P-Value

Measures how compatible the observed test result is with the null hypothesis.

For the Engle-Granger cointegration test:

- P-value below 0.05: Evidence of cointegration.
- P-value greater than or equal to 0.05: Insufficient evidence of cointegration.

Our p-value was 0.2041.

Therefore, we could not reject the null hypothesis of no cointegration.

### Spread

Measures the difference between an observed price and its estimated price based on the regression relationship.

Spread = KO - (Intercept + Hedge Ratio × PEP)

Positive Spread:
KO is above its estimated price relative to PEP.

Negative Spread:
KO is below its estimated price relative to PEP.

### Mean Reversion

The tendency of a variable to move back toward its historical average.

Mean reversion is not guaranteed.

### Z-Score

Measures how many standard deviations the spread is away from its mean.

Z-Score = (Spread - Mean Spread) / Spread Standard Deviation

- Z-score = 0: Spread is at its historical mean.
- Z-score = +2: Spread is two standard deviations above its mean.
- Z-score = -2: Spread is two standard deviations below its mean.

## 4. Trading Rules

Long Spread:
- Enter when Z-score is less than or equal to -2.
- Buy KO and short PEP.
- Exit when Z-score reaches or crosses zero.

Short Spread:
- Enter when Z-score is greater than or equal to +2.
- Short KO and buy PEP.
- Exit when Z-score reaches or crosses zero.

Additional Rules:
- Only one trade at a time.
- Use previous day's Z-score for next-day close execution.
- Close any remaining trade on the final testing date.
- Deduct transaction costs at entry and exit.

## 5. Profit and Return Calculation

Long Spread Profit = Exit Spread - Entry Spread

Short Spread Profit = Entry Spread - Exit Spread

Gross Exposure = KO Price + Hedge Ratio × PEP Price

Transaction Cost = 0.001 × (Entry Exposure + Exit Exposure)

Trade Return = (Profit - Transaction Cost) / Entry Exposure

Total returns are calculated by compounding completed trade returns.

## 6. Results

| Metric | Result |
|---|---:|
| Hedge Ratio | 0.3641 |
| Intercept | 3.6231 |
| Cointegration P-Value | 0.2041 |
| Completed Trades | 3 |
| Win Rate | 66.67% |
| Total Net Return | 4.84% |
| Annualized Return | 0.95% |

Individual Trade Returns:
- Trade 1: +6.13%
- Trade 2: +6.28%
- Trade 3: -7.05%

## 7. Key Findings

- High correlation does not guarantee cointegration.
- The cointegration test did not establish a stable relationship.
- The spread remained away from its historical mean for extended periods.
- The Z-score exceeded +8 during the testing period.
- A large Z-score does not guarantee mean reversion.
- A high win rate does not necessarily produce a strong annualized return.
- Negative or weak research results are valuable findings.

## 8. Limitations

- Only one stock pair was analyzed.
- Fixed hedge ratio, mean and standard deviation.
- No stop-loss or maximum holding period.
- Short-borrow costs and margin requirements were excluded.
- Adjusted closing prices were used as simplified execution prices.
- Intratrade drawdown was not measured.
- Only three completed trades, providing limited statistical evidence.

## 9. Conclusion

Implemented and backtested a pairs trading strategy
using linear regression, cointegration testing,
spread analysis and Z-score thresholds.

Although the strategy generated a positive net return,
the results did not provide convincing evidence
of a reliable mean-reverting trading opportunity.

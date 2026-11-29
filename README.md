# Options Dispersion Research

An empirical investigation of index–constituent volatility dispersion, correlation risk premia and the execution constraints of systematic options trading.

Developed as part of quantitative research at the Hedge Fund Club Mannheim.

## Research Framework

The strategy investigates discrepancies between index-implied volatility and the covariance structure of its constituents. The underlying relationship is

```math
\sigma_I^2 =
\sum_{i=1}^{n} w_i^2 \sigma_i^2
+
2\sum_{i \lt j} w_i w_j \sigma_i \sigma_j \rho_{ij}
```

The implementation uses historical DIA and Dow Jones constituent options, with point-in-time index composition and weights.

- **Covariance estimation:** EWMA with a decay factor of 0.94, missing-observation adjustment, correlation shrinkage and positive-semidefinite matrix repair.
- **Portfolio construction:** Index puts and constituent straddles across vega-matched and variance-weighted portfolios, subject to tracking, concentration and exposure constraints.
- **Signal calibration:** Expected option P&L forecasts and exponentially weighted calibration using previously completed opportunities.
- **Execution:** Five-session target holding periods, lagged delta hedging, transaction-cost sensitivity, collateral constraints and funding costs.

## Empirical Results

The reference backtest covers January 2016 to November 2026, with a development period of 2018–2021 and a designated out-of-sample period beginning in 2022.

| Metric | Full period | Out-of-sample |
| :--- | ---: | ---: |
| Trading-only CAGR | 2.05% | -0.43% |
| Trading-only Sharpe | 0.62 | -0.09 |
| Maximum drawdown (trading only) | -4.96% | -6.23% |
| CAGR including collateral interest | 4.36% | 3.77% |
| Sharpe including collateral interest | 1.38 | 1.04 |
| Trades | 115 | 40 |

![Portfolio equity and drawdown](reports/figures/equity_drawdown.png)

The correlation analysis records a mean implied–realised gap of 4.40 percentage points across 2,047 paired observations. These observations involve overlapping realised windows and different implied and realised horizons.

![Implied and realised correlation](reports/figures/implied_realized_correlation.png)

The observed correlation differential did not translate into robust out-of-sample trading profitability. Performance deteriorated under bid–ask spread stresses, highlighting the distinction between theoretical dispersion opportunities and executable returns.

Further results:
[Forecast diagnostics](reports/reference/forecast_metrics.csv) ·
[Execution sensitivity](reports/reference/metrics.csv) ·
[Exposure sensitivity](reports/leverage/overview.csv)

## Limitations

- Reference execution assumes hypothetical midpoint fills.
- Fractional option equivalents and limited displayed market depth constrain practical scalability.
- The margin model is an approximation, not a broker margin calculation.
- Index puts and constituent straddles create asymmetric volatility exposure.
- Collateral interest is reported separately from trading P&L.

The results do not establish persistent, executable alpha.

## Reproduction

Requires Python 3.12 or later.

```bash
git clone https://github.com/Charlie-Karstan/options-dispersion.git
cd options-dispersion

python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev,notebook]"

ewma-cal reference
ewma-cal reference --period OOS

pytest -q
```

The public [research notebook](notebooks/prof2_EWMA_CAL.ipynb)
can be executed using the committed reporting artifacts without access
to proprietary market inputs.

Full market replay requires independently obtained, licensed data.
See the [input specification](docs/data.md) and
[publication audit](docs/publication.md).

## Repository Structure

```text
src/ewma_cal/    Pricing, covariance, signals, hedging and execution
config/         Frozen research and sizing parameters
tests/          Numerical invariants and portfolio sizing tests
notebooks/      Research analysis and visualisation
reports/        Reference results and sensitivity analysis
docs/           Data specifications and reproducibility
```

Market data sources: Market Data, LSEG and Yahoo Finance.
Underlying proprietary market datasets are not distributed.


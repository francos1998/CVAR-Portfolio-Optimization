# Portfolio Optimization Using Conditional Value-at-Risk (CVaR)

Linear programming project minimizing tail risk across a 100-stock NASDAQ portfolio, built for RM 294: Optimization I at the McCombs School of Business, UT Austin.

**Team:** Melissa Cai Shi, Grace Lin, Abhigyan Pandya, Franco Salinas
**Course:** RM 294 Optimization I, Fall 2025

## Overview

The project builds and stress-tests portfolios that minimize Conditional Value-at-Risk (CVaR), a risk measure that captures average losses in the worst-case tail of the return distribution, rather than a single loss threshold like Value-at-Risk (VaR). All optimization models are formulated as linear programs and solved with Gurobi.

Using daily returns for 100 NASDAQ-100 constituents, the analysis:

1. Builds a static portfolio optimized on 2019 data and tests it out-of-sample against 2020, a year defined by the COVID-19 market crash
2. Examines how the risk-tolerance parameter (β) reshapes portfolio composition
3. Compares minimizing average daily CVaR against minimizing the worst single month's CVaR
4. Re-optimizes monthly through 2020 using a rolling 12-month window, to test whether adaptive rebalancing manages tail risk better than a static allocation
5. Quantifies how stable (or unstable) that monthly rebalancing is in practice, and proposes a turnover constraint to control it

## Key Results

| Metric | Optimized Portfolio | NDX Index |
|---|---|---|
| 2019 CVaR (in-sample) | 1.11% | 2.44% |
| 2020 CVaR (out-of-sample, static weights) | 4.58% | 5.59% |

- The static 2019-optimized portfolio cut in-sample tail risk to less than half of the NDX benchmark, but that edge eroded sharply out-of-sample in 2020, underscoring that a portfolio optimized for one market regime doesn't transfer cleanly to another.
- Monthly re-optimization with a rolling 12-month window reduced mean realized 2020 CVaR to 2.94%, more than a third below the static portfolio's 4.58%, though risk still spiked to 8.93% during the March 2020 crash month.
- That adaptiveness came at a cost: the rolling strategy produced 43 instances across the year where a single stock's weight moved by more than 5% month-to-month, which would carry real transaction costs. The report proposes a constraint capping month-to-month weight changes as a practical fix.

Full methodology, all six parts, and the final recommendation are in [`docs/project_report.pdf`](docs/project_report.pdf).

## Repository Structure

```
cvar-portfolio-optimization/
├── notebooks/
│   └── cvar_portfolio_optimization.ipynb   # Full analysis, Parts 1-6
├── docs/
│   ├── project_report.pdf                  # Written report with methodology and findings
│   └── figures/                            # Charts exported from the notebook's own output
└── LICENSE
```

## Methodology Notes

- **Data:** Daily prices for 100 NASDAQ-100 constituents across 2019 and 2020, converted to daily returns. The NDX index column is excluded from the optimization universe and used only as a benchmark. The raw price CSVs were provided by the course and are not redistributed here (see Data below).
- **Base model (Part 2):** Minimizes 95% CVaR subject to a minimum expected daily return, full investment, and no short-selling.
- **Beta sensitivity (Part 3):** Re-solves the base model at β = 0.90, 0.95, and 0.99 to show how risk aversion concentrates the portfolio into fewer holdings.
- **Min-max monthly CVaR (Part 4):** Instead of minimizing average daily CVaR, minimizes the worst month's CVaR across 2019, trading a slightly higher average risk for a more defensive worst-case profile.
- **Dynamic re-optimization (Part 5):** Re-solves the base CVaR model at the start of every month in 2020 using a trailing 12-month return window, then evaluates realized CVaR on that month's actual returns.
- **Stability analysis (Part 6):** Measures month-to-month turnover in the dynamic strategy and proposes a linear constraint bounding any single stock's weight change to 5% per rebalance.

## Data

This repository does not include the underlying `stocks2019.csv` / `stocks2020.csv` price files, since they were provided as part of the course assignment. To run the notebook, supply your own daily price data for the same universe, formatted with a date index and one column per ticker (plus `NDX`).

## Tech Stack

Python, pandas, NumPy, Matplotlib, Gurobi (`gurobipy`)

## License

MIT

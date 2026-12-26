# Structured Note Term-Sheet Registry & Autocallable PV Pricer

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sudhars97/Structured-Note-Term-Sheet-Registry/blob/main/notebooks/Term_Sheet_Registry_PV.ipynb)

A JSON term-sheet registry, a risk-neutral Monte Carlo pricer with an exact par-coupon solution, and a DuckDB audit store for four illustrative autocallable notes.

## Results (market data as of 2026-12-18)

| Note | Structure | Indicative cpn p.a. | PV | Std. error | Par cpn p.a. | Call prob. | KI prob. | WAL (yrs) | 5th pct PV |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| NOTE-001 | Classic Weighted Autocall | 9.00% | 1.0280 | 0.0002 | 4.91% | 83.67% | 0.51% | 0.7282 | 1.0111 |
| NOTE-002 | Step-Down Worst-Of Autocall | 13.00% | 1.0328 | 0.0010 | 9.89% | 61.74% | 11.95% | 1.3338 | 0.6212 |
| NOTE-003 | Defensive Deep-Barrier Worst-Of | 10.00% | 1.0222 | 0.0007 | 7.79% | 53.10% | 3.64% | 1.4164 | 0.9387 |
| NOTE-004 | Step-Down Worst-Of (Stress Corr) | 13.00% | 1.0302 | 0.0010 | 9.88% | 67.42% | 10.97% | 1.2146 | 0.6268 |

![Payoff distributions](assets/pv_payoff_violin.png)

![Coupons and probabilities](assets/par_coupon_sensitivity.png)

## Run it
Open the notebook in Colab and choose *Runtime > Run all*. It needs access to Google Drive and Yahoo Finance.
See [METHODOLOGY.md](METHODOLOGY.md) for the model.

## Limitations
- PVs exclude issuer credit spread, funding cost, fees and hedging margin, so they are not issue or dealable prices.
- Constant historical volatility and correlation; no implied surface, skew or stochastic volatility.
- Flat risk-free rate and a constant trailing dividend yield.
- Observation dates are evenly spaced model dates, not a holiday calendar.
- Research prototype, not investment advice.

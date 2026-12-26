# Structured Note Term-Sheet Registry & Autocallable PV Pricer

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sudhars97/Structured-Note-Term-Sheet-Registry/blob/main/notebooks/Term_Sheet_Registry_PV.ipynb)

A reproducible Google Colab research project combining a **JSON/MongoDB-ready structured-note term-sheet registry** with a **risk-neutral Monte Carlo present-value (PV) pricer, implied par-coupon solver, and DuckDB audit store**.

## Key Components
- **Versioned Term-Sheet Registry (`registry/term_sheets.jsonl`):** Validates and loads 4 autocallable note structures (weighted basket, step-down worst-of, defensive deep-barrier, and stress-correlation clone).
- **Risk-Neutral PV & Par-Coupon Engine:** Discounts all coupon and redemption cash flows at `r = 4.50%` across 25,000 antithetic paths and solves for the fair par coupon (`E[PV] = 1.00`).
- **Hybrid Storage:** JSONL document metadata paired with Apache Parquet and DuckDB (`valuation_runs`) for analytical queries.

## Valuation & Calibration Results

| Note ID | Structure | Indic. Cpn (p.a.) | PV Price | Par Cpn (p.a.) | Call Prob | KI Prob | WAL (Yrs) | 5th Pct PV |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| NOTE-001 | Classic Weighted Autocall | 0.0900 | 1.0274 | 0.0475 | 0.8673 | 0.0034 | 0.6787 | 1.0111 |
| NOTE-002 | Step-Down Worst-Of Autocall | 0.1300 | 1.0396 | 0.0909 | 0.6902 | 0.1133 | 1.2399 | 0.6391 |
| NOTE-003 | Defensive Deep-Barrier Worst-Of | 0.1000 | 1.0265 | 0.0730 | 0.6094 | 0.0338 | 1.3241 | 0.9387 |
| NOTE-004 | Step-Down Worst-Of (Stress Corr) | 0.1300 | 1.0367 | 0.0914 | 0.7190 | 0.1098 | 1.1672 | 0.6432 |

## Visual Diagnostics

### Primary Note Payoff Density & Risk Boundaries
![Structured Note Payoff Densities & Risk Boundaries](assets/pv_payoff_alternative_violin.png)

### Implied Par Coupon & Risk Sensitivities
![Indicative vs. Implied Par Coupon & Risk Probabilities](assets/par_coupon_sensitivity.png)

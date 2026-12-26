# Structured Note Term-Sheet Registry & PV Pricing Methodology

## 1. Architecture & Storage Split
- **Document Registry (`registry/term_sheets.jsonl`):** Versioned JSON/BSON-ready contract definitions (underlyings, basket weights, observation schedule, step-down autocall barriers, memory-coupon flags, knock-in rules). Maps 1:1 to a MongoDB document collection while remaining runnable offline.
- **Analytical Store (`DuckDB` + `Parquet`):** Stores aligned daily market prices (`market_prices`) and valuation audit logs (`valuation_runs`) keyed by `run_id` and `note_id`.

## 2. Market Data & Parameter Estimation
- **Universe:** `SPY, QQQ, TLT, GLD` via `yfinance` (`auto_adjust=True`).
- **Annualized Volatility:**
  - `SPY`: 16.91%
  - `QQQ`: 23.00%
  - `TLT`: 15.26%
  - `GLD`: 18.85%

## 3. Risk-Neutral Valuation & Par-Coupon Calibration
- **Dynamics:** Correlated geometric Brownian motion with 25,000 antithetic paths under risk-neutral drift `r = 4.50%` (flat curve, `q = 0`).
- **Discounting:** All coupons and principal redemptions at observation date `t_k` are discounted by `exp(-r * t_k)`.
- **Par-Coupon Solver:** Uses `scipy.optimize.brentq` to solve for the quarterly coupon rate `c*` such that `E[PV(c*)] = 1.00`.

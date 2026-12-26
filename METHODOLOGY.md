# Methodology

## Data
- Universe: SPY, QQQ, TLT, GLD from Yahoo Finance, 2021-01-04 to 2026-12-18 (1498 sessions).
- Volatility and correlation: daily log returns of dividend-adjusted prices.
- Dividend yield: trailing 12-month distributions divided by the unadjusted close.
- Inputs: SPY: vol 16.91%, yield 1.36%, QQQ: vol 23.00%, yield 0.46%, TLT: vol 15.26%, yield 5.28%, GLD: vol 18.85%, yield 0.00%.

## Model
- Correlated geometric Brownian motion, 25,000 paths in antithetic pairs, seed 42.
- Drift r - q with r = 4.50% and q = ln(1 + yield). Cash flows are discounted at r.
- Stress correlation: rho + 0.25 * (1 - rho) off the diagonal, so correlations only rise.
- Par coupon: PV is linear in the coupon, so c* = (1 - PV of principal) / PV of a unit coupon.

## Storage
- `registry/term_sheets.jsonl`: versioned contract definitions.
- DuckDB (kept locally, not published): `market_prices` and an appended `valuation_audit` log.

# CountyLevelHealthcareCostSavingsEstimator
Illustrative Python model (Apache-2.0) by Global HC Analytics estimating 5-year U.S. county-level healthcare cost savings, regional pod gating, 5-year census denominators, and Monte Carlo uncertainty. All Variables Adjustable, and this could likely be used in other countries as well if they have the input data.

# V1: American County-Level Healthcare Cost Savings Estimator

Illustrative 5-year rollout, overlap-adjusted savings, market-concentration pod gating, Monte Carlo uncertainty, and county-weight allocation model from **Global HC Analytics LLC** (`theghca.com`).

> **Disclaimer:** All inputs are hypothetical and illustrative—not measured savings, actuarial pricing, CMS/all-payer claims estimates, or legal, financial, investment, or medical advice. County-level output allocations are accounting allocations, not evidence of realized savings in any county.

## Features

- **Five-Year Rollout Engine (`evaluate_model`)**: Models gradual adoption (`annual_ramp`), annual administrative overhead, 5-year census/outcomes denominator costs, implementation costs, budget-equivalent survey FTE proxies, and bisection break-even discount rates.
- **Overlap Deduplication (`annual_components`)**: Reduces double-counting across contracting compression and outcomes/risk-adjustment lifts via `overlap_share`.
- **Market-Concentration Gating (`leverage`)**: Gates standalone bargaining leverage when `concentration_index` exceeds `concentration_threshold`, with optional recovery via regional pods.
- **Monte Carlo Uncertainty (`monte_carlo`)**: Simulates P10/P50/P90 five-year net savings paths and positive-outcome share over assumed (non-calibrated) parameter bounds.
- **County Weight Allocation (`allocate_counties`)**: Proportionally allocates five-year baseline net totals using user-supplied CSV weights (`county_id,spending_weight`).
- **Strict JSON Config Overrides (`load_config`)**: Rejects unknown keys and validates numeric/boolean bounds before running.

## Installation

```bash
pip install numpy pandas

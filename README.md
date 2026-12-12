# growth-metrics-kit

[![CI](https://github.com/calebjunwoo/growth-metrics-kit/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/calebjunwoo/growth-metrics-kit/actions/workflows/ci.yml)

Small Python calculators for the numbers a growth team argues about: CAC payback, LTV, the K-factor of a referral loop, and how many users an A/B test needs. No dependencies, typed, and usable as a library or from the command line. On PyPI.

## Why it exists

These formulas are short, and they still get implemented slightly differently in every spreadsheet. The usual mistakes are paying back CAC from revenue instead of gross margin, forgetting that a K-factor of 1 or more has no ceiling, and sizing a test without saying what effect it can detect. This package puts each one in a function with validated inputs and tests, so the assumptions are written down.

## Install

```sh
pip install growth-metrics-kit
```

Python 3.10 or later.

## Use it

```python
from growth_metrics_kit import ab_sample_size, cac_payback_months, k_factor, ltv, viral_total_users

cac_payback_months(cac=200, monthly_revenue_per_customer=50, gross_margin=0.8)  # 5.0 months
ltv(monthly_revenue_per_customer=50, gross_margin=0.8, monthly_churn=0.05)  # 800.0

k = k_factor(invites_per_user=5, invite_conversion=0.15)  # 0.75
viral_total_users(initial_users=1000, k=k, cycles=5)  # about 3,288 users

ab_sample_size(baseline_rate=0.10, mde=0.02)  # 3841 per variant
```

The same calculations from a terminal:

```sh
growth-metrics cac-payback --cac 200 --monthly-revenue-per-customer 50 --gross-margin 0.8
# {"cac_payback_months": 5.0}

growth-metrics ab-sample-size --baseline-rate 0.10 --mde 0.02
# {"sample_size_per_variant": 3841}
```

## Design choices

- Each formula is a typed function with validated inputs, so the assumptions are written down rather than buried in a spreadsheet cell.
- No runtime dependencies: the package uses only the standard library, and the CLI prints JSON so the numbers can be piped into other tools.
- Inputs outside a function's domain raise a clear error — in the CLI, a message on stderr and exit code 2 — instead of returning a plausible-looking wrong number.

## Verification

Tests cover hand-worked values, the edges (churn at 0 and 1, K above 1, zero CAC, rates of 0 and 1) and the CLI, including its JSON output and error exit codes. CI runs the suite with coverage on Python 3.10 through 3.14, and lints and type-checks with ruff and mypy.

```sh
pip install -e ".[dev]"
pytest
```

## Scope

These are closed-form calculators with documented assumptions, not a modelling library: no confidence intervals beyond the sample-size formula, no cohort retention curves, no discounted LTV, no currency handling, and no sequential testing.

## Licence

MIT.

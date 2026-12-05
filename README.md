# growth-metrics-kit

[![CI](https://github.com/calebjunwoo/growth-metrics-kit/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/calebjunwoo/growth-metrics-kit/actions/workflows/ci.yml)

Small Python calculators for the numbers a growth team argues about: CAC payback, LTV, the K-factor of a referral loop, and how many users an A/B test needs. No dependencies, typed, and usable as a library or from the command line.

## Why it exists

These formulas are short, and they still get implemented slightly differently in every spreadsheet. The usual mistakes are paying back CAC from revenue instead of gross margin, forgetting that a K-factor of 1 or more has no ceiling, and sizing a test without saying what effect it can detect. This package puts each one in a function with validated inputs and tests, so the assumptions are written down.

## Install

```sh
pip install git+https://github.com/calebjunwoo/growth-metrics-kit
```

Python 3.10 or later. A PyPI release will follow once the first version is tagged.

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

```console
$ growth-metrics payback --cac 200 --revenue 50 --margin 0.8 --churn 0.05
payback_months: 5
ltv: 800
ltv_to_cac: 4

$ growth-metrics sample-size --baseline 0.10 --mde 0.2 --relative --power 0.9
users_per_variant: 5142
```

Add `--json` to any command for machine-readable output. Bad input exits with code 2 and a message that names the field.

## What each function assumes

| Function | Formula | Assumption to keep in mind |
|---|---|---|
| `cac` | spend / new customers | Spend and customers must cover the same period |
| `cac_payback_months` | CAC / (monthly revenue x gross margin) | Constant revenue per customer, no churn during payback |
| `ltv` | monthly revenue x margin / monthly churn | Constant churn, so it overstates LTV when early churn is high |
| `k_factor` | invites per user x invite conversion | Ignores how long a cycle takes |
| `viral_total_users` | seed x (1 - k^(n+1)) / (1 - k) | Every cycle behaves the same |
| `ab_sample_size` | Two-proportion z-test, normal approximation | Fixed sample size, no peeking. Weak for very small rates or very small samples |

## How it was checked

- Unit tests (39) cover the formulas, input validation and the command line.
- The sample-size formula is checked against a worked example (10% to 12%, 80% power, 3,841 per variant), and against a simulation: the test runs 1,500 fake experiments at the computed size and requires a z-test to find the lift 77% to 83% of the time.
- To confirm that the simulation can fail, I broke the power term on purpose and the test went red.
- CI runs ruff, mypy in strict mode and the tests on Python 3.10 to 3.13, builds the package, and scans the history for secrets.

Not covered: sequential testing, multiple variants, revenue metrics with unequal variance, and cohort-based LTV. They would each be separate functions.

## Built with

Written with Claude Code and Codex, tests first. I read and ran every test, including the mutation check above.

## License

MIT

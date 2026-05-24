## Causal Inference: Matching, Regression Discontinuity, and Synthetic Control

This project applies three distinct causal inference methodologies to three different datasets, demonstrating the appropriate use cases, assumptions, and interpretation of each approach. Together, these studies form a comprehensive survey of modern quasi-experimental methods used in economics, business analytics, and policy evaluation.

---

## Problem Statement

Each method addresses a different causal identification challenge:

- Propensity Score Matching: How do we estimate treatment effects when treatment assignment is not random but depends on observable covariates?
- Regression Discontinuity: How do we exploit a rule-based cutoff to estimate the causal effect of a threshold-triggered intervention?
- Synthetic Control: How do we construct a credible counterfactual for a single treated unit with no perfect comparison group?

---

## Scope of Work

- Study 1 (Matching): Apply propensity score matching to balance treatment and control groups on observable consumer characteristics and estimate the treatment effect on purchasing behavior
- Study 2 (Regression Discontinuity): Exploit a bidding threshold in an online auction dataset to estimate the causal effect of crossing the cutoff on click-through rate
- Study 3 (Synthetic Control): Replicate the California Proposition 99 tobacco control case study, constructing a synthetic California from donor states to estimate the policy's effect on per-capita cigarette sales

---

## How I Achieved It

For the Matching study, `matching.csv` provides consumer-level data (income, education, session counts, purchase history). Propensity scores were estimated and used to match treated and control consumers before computing the treatment effect on sales outcomes.

For the Regression Discontinuity study, `rd.csv` provides auction-level data with bids and click-through rates. The discontinuity at the bid cutoff was exploited to estimate a local average treatment effect using local linear regression.

For the Synthetic Control study, `smoking.csv` provides state-year panel data on cigarette sales and economic covariates. Donor state weights were optimized to minimize pre-treatment fit, and the post-treatment gap between California and its synthetic counterpart measures the policy effect.

Full analysis is in `causal_inference_methods_analysis.pdf`.

---

## Technical Stack

- Analysis: Propensity Score Matching, Regression Discontinuity (local linear regression), Synthetic Control
- Data: `matching.csv`, `rd.csv`, `smoking.csv`
- Documentation: `causal_inference_methods_analysis.pdf`

---

## Results

Matching: After balancing on observable covariates, the estimated treatment effect on consumer spending differed from the naive difference, confirming the presence of selection bias in the unmatched comparison.

Regression Discontinuity: A sharp discontinuity in click-through rate at the bid threshold provided strong evidence of a causal effect, with the local average treatment effect quantified using the bandwidth-selected local linear estimator.

Synthetic Control: The constructed synthetic California closely tracked actual cigarette sales in the pre-Proposition 99 period. Post-1989, actual California sales fell below the synthetic control, yielding an estimate of the policy's impact on per-capita cigarette consumption consistent with the seminal Abadie, Diamond, and Hainmueller (2010) findings.

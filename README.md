# Likert Scale Significance Heuristic

A lightweight, single-file browser tool for quickly checking whether clustering on one option of a Likert-style scale is likely non-random.

**Live:** https://felipe-furtado.github.io/likert-heuristic/

## What it does

Given a sample size, number of scale options, and the observed share in one option, the tool runs a one-sided binomial proportion z-test against a uniform null hypothesis (responses equally distributed across all options). It returns a p-value, a verdict, and a visual bar showing how the observed share compares to the significance threshold.

## Inputs

| Field | Description |
|---|---|
| Sample size (n) | Total number of survey responses |
| Scale options (k) | Number of points on the scale (e.g. 5 for a standard Likert scale) |
| Share in one option (%) | Percentage of responses that fell on the option you're examining |

## Interpretation

| Result | Meaning |
|---|---|
| **p < 0.05** | Non-random clustering — statistically significant at the 5% level |
| **0.05 ≤ p < 0.10** | Borderline — suggestive but below the standard threshold |
| **p ≥ 0.10** | Consistent with chance under a uniform distribution |

The reference matrix at the bottom shows the threshold percentage for a range of sample sizes at the currently selected k, so you can quickly sanity-check results without entering each one individually.

## Caveats

- The uniform null is a conservative baseline — real response distributions are rarely uniform. Use this as a screening heuristic, not a conclusive test.
- The normal approximation to the binomial works best for n ≥ 30. Results for very small samples should be interpreted cautiously.
- Statistical significance does not imply practical importance. Always consider the absolute difference from the expected count alongside the p-value.

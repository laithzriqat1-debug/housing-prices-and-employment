# Effects-of-The-Minimum-Wage-
# House Prices and Employment in Finance and Insurance

**How closely does employment in finance and insurance track house prices?**

I used Stata and panel data covering **2000–2024** to compare three estimates of this relationship. A 1% increase in house prices was associated with **1.12% higher employment** in the ordinary least squares model and **0.20% higher employment** in the instrumental variables model with fixed effects.

The estimates were positive across all three models, but their size depended heavily on how the model accounted for other forces affecting housing and employment.

## Regression results

| Model | Estimated employment change for a 1% increase in house prices |
| --- | ---: |
| Ordinary least squares (OLS) | +1.12% |
| Instrumental variables (IV) | +0.03% |
| Instrumental variables with fixed effects (IV + FE) | +0.20% |

The largest shift came when moving from OLS to IV. Adding fixed effects then raised the estimate from 0.03% to 0.20%. Even after that increase, the estimated employment response was less than one-fifth of the OLS estimate.

## Why compare three models?

A local economic expansion can raise demand for housing and financial services at the same time. Employment growth can also increase household purchasing power and push up house prices. Both possibilities make the OLS estimate difficult to interpret as a causal effect.

- **OLS** establishes the baseline relationship between house prices and sector employment.
- **IV** uses housing supply elasticity as an instrument for house prices. The idea is that when housing demand rises, prices may rise more sharply in places where builders have less room to expand supply.
- **IV with fixed effects** adds controls for systematic differences captured by the fixed effects. Comparing the two IV estimates shows how much those controls matter.

The regressions also include the debt-to-income ratio (DTI) to account for household debt relative to income.

## How to interpret the evidence

The central question for the IV analysis is whether housing supply elasticity affects financial-sector employment through channels other than house prices. For example, if construction activity changes demand for lending services directly, the instrument may also capture that relationship.

The table reports point estimates. Evaluating their precision requires the regression standard errors, and a causal interpretation depends on the strength and validity of the instrument.

---

**Laith Al-Zriqat** · Business Analytics and Economics · Cleveland State University

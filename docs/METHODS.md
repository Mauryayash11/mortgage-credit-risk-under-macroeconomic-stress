# How the mortgage models work

[Project overview](../README.md) · [Data sources](DATA_RIGHTS.md) · [Reproduction guide](REPRODUCIBILITY.md)

Two forecasts appear throughout the study. They use the same underlying mortgage histories but answer different questions.

| Forecast | Question | How the result is used |
| --- | --- | --- |
| One quarter | Which active loans will first default next quarter? | Compare predictors, model families and calibration rules |
| Eight quarters | How much principal will default before repayment over two years? | Estimate losses, simulate portfolio risk and compare allocations |

## 1. When a loan leaves the risk set

At each quarter end, an active loan with a positive balance can enter the sample. The first serious delinquency, qualifying credit exit, repayment or break in observation ends the relevant history. A later return to current status informs recovery research. It cannot undo an earlier first default.

The distinction between payoff and a missing report matters. A payoff settles the contract. A missing report leaves the outcome uncertain. [Notebook 01](../notebooks/01_data_and_eda.ipynb) shows how the event rules handle both cases.

## 2. How much information does geography add?

The comparison in [notebook 02](../notebooks/02_default_models.ipynb) selects a fixed 10% of loan identifiers and keeps their labelled histories together. Each model sees the same rows. Differences in scores therefore reflect the specification and fit rather than changes in the test population.

| Model | Information added at this step |
| --- | --- |
| M1 | Credit score, original leverage, debt burden, coupon, term and loan age |
| M2 | National unemployment, house prices, real GDP growth, the effective federal funds rate and mortgage rates |
| M3 | State unemployment, local house prices and state intercepts with shrinkage |
| M4 | Real household income, saving, inflation, industrial production and the yield spread |
| M5 | Housing declines interacting with leverage and unemployment interacting with debt burden |

Training ends in 2015. Outcomes from 2016–18 supply calibration history. The intercept adjustment window is chosen on 2019, and the test runs from 2020 through June 2026. The separate rolling slope experiment followed inspection of the initial scores, so it needs a future validation window.

The comparison uses four-quarter blocks to keep nearby observations together. For M5 minus M2, the paired difference in log loss was +0.000028. The block interval extended from −0.000248 to +0.000251. Either model could look better under a different mix of quarters.

## 3. From a default probability to expected loss

Let $d_k$ be the chance of first default in quarter $k$ given that the loan is active. Let $r_k$ be the probability of payoff conditional on avoiding default. Starting with $S_0=1$, the three possible outcomes divide the previous quarter’s surviving share as follows.

$$
\Delta D_k=S_{k-1}d_k,\qquad
\Delta P_k=S_{k-1}(1-d_k)r_k,\qquad
S_k=S_{k-1}(1-d_k)(1-r_k).
$$

The three terms sum to $S_{k-1}$. This gives a useful implementation check. Across all quarters, cumulative default, cumulative payoff and remaining survival must total one.

[Notebook 03](../notebooks/03_credit_loss.ipynb) combines this timing with outstanding principal, expected loss severity and a discount factor.

$$
EL=\sum_{i,k}\Delta D_{ik}\,EAD_{ik}\,LGD_{ik}\,DF_{ik}.
$$

Exposure at default (EAD) follows scheduled principal, including deferred amounts. Loss given default (LGD) combines the chance of positive loss with the expected size of that loss. The first discount brings recovery cash flows back to default. The second brings the resulting loss back to the forecast date.

The target caps losses at principal over a 36-month workout window. A completed window with no recorded exit contributes zero under this convention. An unresolved case stays unlabelled. If known losses total $K$, unresolved exposure is $U$ and total exposure is $E$, the feasible portfolio loss rate lies between $K/E$ and $(K+U)/E$.

## 4. How a scenario reaches the portfolio

[Notebook 04](../notebooks/04_macro_stress.ipynb) fixes the opening book at December 2025. A credit outcome in quarter $t$ uses economic information from $t-2$. The first two forecast quarters therefore share historical readings. Differences between scenarios begin in 2026 Q3.

For the regional experiment, the national path carries forward the latest local gap. A second run removes that gap in future quarters while retaining state intercepts. The regional paths are modelling assumptions. The Federal Reserve publishes the national supervisory scenarios.

The effective federal funds rate moves with the three-month bill yield. Relative national house-price changes extend the FHFA index. Four quarterly log growth rates give annual log income growth. Saving, CPI growth and industrial production growth remain at the latest complete readings.

## 5. Why the stress multiple changed

[Notebook 05](../notebooks/05_tail_risk.ipynb) changes the default specification while keeping payoff, severity, scheduled exposure and discounting fixed. [Notebook 06](../notebooks/06_revalidation.ipynb) conducts a separate comparison of the reference exit and severity equations.

| Reference specification | Baseline loss | Severe loss | Multiple |
| --- | ---: | ---: | ---: |
| Original | $22.05m | $56.39m | 2.56 |
| Revised exits only | $30.70m | $43.86m | 1.43 |
| Revised severity only | $15.63m | $31.73m | 2.03 |
| Both revised | $20.42m | $24.38m | 1.19 |

Averaging the two substitution orders attributes $16.66 million of the reduction in the severe loss increment to exits and $13.72 million to severity. Both experiments hold the data snapshot fixed. They cannot identify the effect of switching historical data vintages.

## 6. From a tail estimate to an allocation

For vintage weights $w$, each row $X_b$ supplies the jointly simulated loss rates on one path. At confidence level $\alpha$, expected shortfall can be written as

$$
ES_\alpha(w)=\min_z\left[z+\frac{1}{N(1-\alpha)}
\sum_b\max(X_bw-z,0)\right].
$$

At 99% confidence, 100,000 paths supply 1,000 tail observations. The research capital buffer subtracts expected loss from expected shortfall. Its size depends on assumptions about common shocks, recovery and the model specification.

[Notebook 07](../notebooks/07_portfolio.ipynb) uses 60,000 paths to maximise baseline carry subject to a severe loss limit, concentration bounds and turnover restrictions. The remaining 40,000 paths compare the fixed choices. The opening expected shortfall on that subset can differ from the full-sample estimate because different trials enter the worst 1%.

## Further reading


- [Austin, Lee and Fine (2016), competing risks and cumulative incidence](https://pubmed.ncbi.nlm.nih.gov/26858290/)
- [Gordy (2002), risk-factor foundations of portfolio capital](https://www.federalreserve.gov/econres/feds/a-risk-factor-model-foundation-for-ratings-based-bank-capital-rules.htm)
- [Rockafellar and Uryasev (2000), optimisation of conditional value at risk](https://sites.math.washington.edu/~rtr/papers/rtr179-CVaR1.pdf)
- [Federal Reserve Board, 2026 stress test scenarios](https://www.federalreserve.gov/publications/2026-stress-test-scenarios.htm)

# Mortgage Credit Risk Under Macroeconomic Stress

A mortgage portfolio manager has a choice. One allocation preserves most of the portfolio’s income. Another gives up more income to reduce the risk of large losses. **Which one still meets the loss limit when the simulation is repeated on unseen paths?**

This study follows 400,000 US mortgages from the first monthly report through default, repayment and recovery. It then applies Federal Reserve stress scenarios to a $23.24 billion sample portfolio and compares five allocation strategies.

[Explore the notebooks](#explore-the-notebooks) · [Understand the models](docs/METHODS.md) · [Find the data](docs/DATA_RIGHTS.md) · [Reproduce the analysis](docs/REPRODUCIBILITY.md)

## The decision in numbers

The experiment sets a **$106.85 million limit** on 99% expected shortfall under the severely adverse scenario. Expected shortfall is the average loss in the worst 1% of simulations. The optimiser uses 60,000 paths. Another 40,000 paths test the chosen allocations against the original dollar limit.

| Allocation | Baseline income¹ | Severe expected shortfall | Upper estimate² | Result |
| --- | ---: | ---: | ---: | --- |
| Starting portfolio | $360.75m | $111.45m | $114.28m | Over limit |
| Proportional shift | $338.38m | $107.61m | $110.36m | Over limit |
| Income maximiser | $352.14m | $108.09m | $110.85m | Over limit |
| Buffered | $341.63m | $106.45m | $109.17m | Passes on the point estimate |
| Minimum risk | $286.36m | $99.78m | $102.36m | Passes both checks |

¹ Modelled two-year carry after benchmark funding and expected loss. Actual trading prices and servicing costs are unavailable.

² Upper endpoint of the simulation interval for expected shortfall, conditional on the fitted model.

The income maximiser reduced risk relative to the starting book but missed the limit by **$1.24 million**. Only the minimum-risk allocation cleared both checks. It gave up $74.39 million of baseline income for $11.68 million less severe expected shortfall. The two measures come from different scenarios. The trade-off warrants a pricing review before any action.

![Severe expected shortfall and changes from the starting portfolio across five allocations](docs/portfolio.png)

The dashed line on the left marks the loss limit in basis points of opening principal. The buffered estimate falls just inside the limit, but its interval crosses the line. Only the minimum-risk interval stays entirely below it. The chart labels the income maximiser as **Primary**.

The [portfolio notebook](notebooks/07_portfolio.ipynb) explains the constraint in step 117 and tests it in step 121.

## Three findings behind the decision

**Ranking and calibration tell different stories.** In the December 2023 two-year backtest, the revised default model improved AUC from 0.742 to 0.826. Observed defaults still reached 3.14 times the forecast. [Inspect the selection and backtest in step 97](notebooks/06_revalidation.ipynb).

**A good average can hide a timing problem.** In a separate one-quarter experiment, rolling recalibration brought the observed-to-expected ratio from 1.95 to 1.07. AUC held at 0.674 for borrower pairs within a quarter but fell from 0.663 to 0.464 when dates were pooled. [See why the rankings diverged](notebooks/06_revalidation.ipynb).

**Both defaults and recoveries shape the stress result.** On the same book, the severe-to-baseline expected loss ratio fell from 2.56 to 1.19 after the exit and severity models changed. Replacing one model at a time isolates their contributions. [Follow the scenario comparison](notebooks/04_macro_stress.ipynb) and [the decomposition](notebooks/06_revalidation.ipynb).

## Explore the notebooks

All seven notebooks include executed tables, figures and economic interpretations. Open any notebook on GitHub to read the results without downloading the datasets.

For a short read, start with **07** for the decision and **06** for the evidence behind it. For a full reproduction, run **01–07** in order. Step numbers link calculations to the reports they generate.

| Notebook | Question | Main techniques |
| --- | --- | --- |
| [01 · Data and exploration](notebooks/01_data_and_eda.ipynb) | What happens when a monthly observation is missing? | DuckDB, event histories, state-level joins |
| [02 · Default prediction](notebooks/02_default_models.ipynb) | Does local information improve the forecast? | Scorecards, boosting, nested logistic models |
| [03 · Credit loss](notebooks/03_credit_loss.ipynb) | How does early repayment change default risk? | Competing risks, recovery and amortisation |
| [04 · Macro stress](notebooks/04_macro_stress.ipynb) | When does a shock reach a mortgage payment? | Time-series forecasts, supervisory scenarios |
| [05 · Tail risk](notebooks/05_tail_risk.ipynb) | How bad can losses become when defaults cluster? | Factor models, Monte Carlo, validation |
| [06 · Revalidation](notebooks/06_revalidation.ipynb) | Which changes survive a later backtest? | Calibration, component attribution, economic capital |
| [07 · Portfolio decisions](notebooks/07_portfolio.ipynb) | How much income buys a larger safety margin? | Constrained optimisation and reserved-path testing |

## Reading the evidence

The **one-quarter comparison** uses a fixed 10% loan sample to test geographic and household indicators. The **eight-quarter portfolio model** accounts for competing exits and underpins the analysis of loss, capital and allocation. Their scores answer different questions.

The data cover eight selected Freddie Mac vintages. The historical tests use revised economic data, and the portfolio exercise assumes divisible exposures traded at par. The findings are conditional research estimates. They do not establish performance for an entire lender or regulatory capital adequacy.

## Running locally

To rerun the models or explore the interactive dashboards, start with the [setup guide](docs/REPRODUCIBILITY.md). It covers the pinned Windows environment, file checks and report locations. The [data guide](docs/DATA_RIGHTS.md) lists all 26 inputs and the terms that govern access.

The repository includes code, documentation, input fingerprints and aggregate research results. Source datasets, loan-level extracts, fitted models and interactive dashboards stay local. No open-source licence has been granted.

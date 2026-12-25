# Running the seven notebooks

[Project overview](../README.md) | [Model design](METHODS.md) | [Source files](DATA_RIGHTS.md)

For a quick environment check, complete the first section and run the first code cell in [notebook 01](../notebooks/01_data_and_eda.ipynb). The remaining cells require the reference datasets.

## Check the environment

The reference run used Windows x64 and CPython 3.11.7. From the repository root, create a clean environment in PowerShell.

~~~powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --only-binary=:all: --require-hashes -r requirements-win-py311.lock
.\.venv\Scripts\python.exe -m pip check
~~~

The [wheel lock](../requirements-win-py311.lock) fixes dependency versions and hashes for Windows. The [direct requirements](../requirements.txt) are the versions checked at startup. The [Conda file](../environment.yml) provides an alternative environment definition that has not been independently tested.

Select the environment's Python interpreter in VS Code or register a Jupyter kernel.

~~~powershell
.\.venv\Scripts\python.exe -m ipykernel install --user --name mortgage-risk --display-name "Mortgage risk (3.11)"
~~~

The first cell imports the analytical packages and creates local directories. Its working directory can be the repository root or the notebooks folder. The last notebook also uses Microsoft Edge at its Windows installation path and Poppler's pdftoppm utility on PATH to check the dashboard and printable brief.

## Prepare the data

1. Work in a local research copy with empty output directories. Follow the [source guide](DATA_RIGHTS.md) to obtain the 26 files.
2. Match the names and directory structure in the [manifest](input-hashes.csv). Do not unpack or resave the originals.
3. Continue notebook 01. A missing file or a different SHA-256 digest stops the run. For a revised release, compare definitions, units, dates and missing codes before creating a separate versioned snapshot.
4. Run the notebooks in numerical order. Start a fresh kernel for each notebook and execute its cells from top to bottom. Each stage reads files produced by earlier stages. Use only locally generated model objects from the same run.

## Where to check the results

Step numbers connect each calculation to the reports written to disk. Phase numbers distinguish earlier and revised model specifications within the seven notebooks.

| Notebook | Steps | Model phases | Main checkpoint |
| --- | --- | --- | --- |
| 01 | 00-16 | 0-3 | Panel keys, first events, missing months and portfolio mix |
| 02 | 17-32 | 4 and 4B | Temporal split and default calibration |
| 03 | 33-51 | 5-6 | Competing probabilities, exposure and severity |
| 04 | 52-73 | 7-8 | Lag alignment and scenario loss reconciliation |
| 05 | 74-93 | 9-10 | Simulation moments and backtesting |
| 06 | 94-112 | 11-12 | Component changes, uncertainty and revised capital |
| 07 | 113-132 | 13-14 | Frozen allocations and private reporting |

## Checks that matter

- **Panel construction.** Loan and reporting month must be unique together. The last 105,523 quarter-end snapshots have no known next-quarter outcome. They remain visible in the coverage report.
- **Probability accounting.** Default, repayment and continuing survival must add to one. The first two forecast quarters share the same lagged economic inputs under both scenarios.
- **Loss reconciliation.** Loan and segment amounts must sum to portfolio loss before rounding. The research buffer equals expected shortfall less expected loss.
- **Portfolio comparison.** The dollar ceiling remains fixed on reserved paths. Every allocation uses the same draws, although each can have a different worst 1%.

## Local outputs

DuckDB stores the analytical tables under database/. The processed panel lives under data/processed/. The outputs/ directory holds models and figures. Tables and local HTML pages appear in reports/.

| Notebook | Additional evidence |
| --- | --- |
| 01 | regional_coverage.csv and the state-quarter panel |
| 02 | ablation.csv, calibration_choice.csv and slope_test.csv |
| 03 | regional_inference.csv, regional_states.csv and regional_quarters.csv |
| 04 | challenger_paths.csv and challenger_states.csv |
| 05 | stress_drivers.csv and stress_states.csv |
| 06 | refit_levels.csv, refit_factors.csv, calibration_review.csv and within_quarter.csv |
| 07 | interaction_support.csv and Model_review.html |

Open reports/129_Dashboard.html for the portfolio decision or reports/Model_review.html for the model comparison. Keep both in the same directory so the link between them works. The reference bundle in reports/132_Portfolio.zip includes the portfolio presentation. The model comparison remains separate.

## Verification record

The publication run started with the 26 verified inputs and empty output directories. Each notebook ran in a fresh kernel, in sequence from 01 to 07. The saved notebooks contain the results of that run.

| Notebook | Code cells | Figures | Formatted tables | Execution and static rendering |
| --- | ---: | ---: | ---: | --- |
| 01_data_and_eda.ipynb | 34 | 7 | 14 | Passed |
| 02_default_models.ipynb | 23 | 17 | 24 | Passed |
| 03_credit_loss.ipynb | 23 | 20 | 31 | Passed |
| 04_macro_stress.ipynb | 27 | 22 | 32 | Passed |
| 05_tail_risk.ipynb | 26 | 21 | 31 | Passed |
| 06_revalidation.ipynb | 24 | 20 | 32 | Passed |
| 07_portfolio.ipynb | 27 | 20 | 23 | Passed |
| **Total** | **184** | **127** | **187** | **Passed** |

The final notebook checked 40 dashboard states in Edge and all six pages of the printable brief. A separate HTML rendering check counted the inline figures and formatted tables and verified that every PNG decoded. The public copies use compressed charts and omit two historical series from one printed table, as described in the [data guide](DATA_RIGHTS.md). The calculations are unchanged.

These checks establish consistency on this snapshot. New data releases require fresh estimation, selection and validation.

# Predicting the Size of Next-Day Stock Market Movements

A DATA222 class project in R and Quarto that asks:

> Can current market uncertainty and recent price movements predict the size of
> the S&P 500's next trading day percentage change, and which modeling method
> predicts it most accurately?

The project compares linear regression, a CART regression tree, and a random
forest against two simple benchmarks, using daily data from 2017 through 2025.
It predicts how *large* the next move will be, not whether the market will go up
or down.

**Author:** Md Ruhul Amin

**Full report:** [Read the PDF](DATA222-Stock-Research-Asif-Amin.pdf)

**Project website:** [Browse the study online](https://webserver.tailf58645.ts.net/index.html)

## Key findings

- **VIX carries predictive information.** Higher VIX readings were associated
  with larger next-day movements (training correlation 0.60, the strongest of
  the four predictors).
- **The selected model beat the average.** VIX-only regression had the lowest
  2023 validation RMSE, so it was the method chosen before testing. On
  2024–2025 data, its RMSE was 12.1% lower than always predicting the
  historical mean.
- **Recent price behavior helped a little.** Adding it to VIX lowered test RMSE
  from 0.675 to 0.664.
- **More complex models did not win.** Neither CART nor random forest beat the
  best linear regression on the test period.

### Test results (2024–2025, 502 trading days)

Errors are in percentage points of absolute return; lower is better.

| Model | RMSE | MAE | RMSE improvement vs. mean |
|:--|--:|--:|--:|
| Full regression | 0.664 | 0.431 | 13.5% |
| **VIX regression** (selected on validation) | 0.675 | 0.440 | 12.1% |
| Random forest | 0.677 | 0.447 | 11.7% |
| Recent-behavior regression | 0.689 | 0.448 | 10.2% |
| CART | 0.694 | 0.445 | 9.5% |
| Mean benchmark | 0.767 | 0.514 | 0.0% |
| Current-movement benchmark | 0.940 | 0.606 | -22.5% |

The full regression did best on the test set, but it was not the model selected
beforehand, and the gaps between models are small. They were not formally tested
for significance.

## Data

Both series were downloaded from [FRED](https://fred.stlouisfed.org/) as daily
closing values for January 2017 through December 2025.

| Series | Original provider | Description |
|:--|:--|:--|
| [`SP500`](https://fred.stlouisfed.org/series/SP500) | S&P Dow Jones Indices | S&P 500 price index, excluding dividends |
| [`VIXCLS`](https://fred.stlouisfed.org/series/VIXCLS) | Cboe | Expected market volatility over about 30 days |

Download URLs, retrieval times, and file hashes are in
`data_raw/source_metadata.csv`. The data belong to their original providers and
are subject to their terms of use.

Cleaning reduced 2,347 raw dated rows to 2,262 observed trading days, then to
2,241 complete modeling rows. Every exclusion is logged in `results/`.

### Variables

| Variable | Role | Meaning |
|:--|:--|:--|
| `next_abs_return` | Response | Absolute % change on the next trading day |
| `vix` | Predictor | VIX close |
| `abs_return` | Predictor | Absolute % change today |
| `volatility_20` | Predictor | Standard deviation of the last 20 daily returns |
| `return_5` | Predictor | % return over the last five trading intervals |

All columns are defined in `data_clean/data_dictionary.csv`.

## Method

Data were split in time order, by outcome date, so that no model was trained on
later information than it was evaluated on.

| Partition | Outcome years | Rows | Purpose |
|:--|:--|--:|:--|
| Training | 2017–2022 | 1,489 | Exploration and initial fitting |
| Validation | 2023 | 250 | Tuning and model selection |
| Test | 2024–2025 | 502 | Final evaluation |

1. Audit the raw files for missing values, duplicates, and invalid entries.
2. Clean and join the series, then build predictors from current and past data only.
3. Explore the training data.
4. Tune CART and random forest, and select a method by validation RMSE.
5. Refit every model on 2017–2023 and evaluate on 2024–2025.

## Repository structure

```text
.
├── DATA222-Proposal-md_Ruhul_amin.qmd     # Research proposal (source)
├── DATA222-Proposal-md_Ruhul_amin.pdf     # Research proposal (PDF)
├── DATA222-Stock-Research-Asif-Amin.qmd   # Full analysis and report (source)
├── DATA222-Stock-Research-Asif-Amin.pdf   # Full report (PDF)
├── data_raw/      # Unedited FRED downloads and source metadata
├── data_clean/    # Tidy daily data, modeling data, and data dictionary
└── results/       # Audits, tuning results, metrics, predictions, fitted models
```

## Reproducing the analysis

You need [R](https://www.r-project.org/), [Quarto](https://quarto.org/), and a
LaTeX installation with XeLaTeX (for example, `quarto install tinytex`). The
saved results were produced with R 4.5.2; package versions are in
`results/sessionInfo.txt`.

Install the R packages:

```r
install.packages(c("knitr", "rmarkdown", "rpart", "rpart.plot", "randomForest"))
```

Then render the report from the project's root folder:

```bash
quarto render DATA222-Stock-Research-Asif-Amin.qmd
```

This creates the PDF report and regenerates the files in `data_clean/` and
`results/`. It uses the saved raw data, so no new download is needed.

## Limitations

- The study covers one index, one time window, and four predictors.
- Model selection relied on a single validation year.
- Rare market shocks have a large effect on RMSE and are hard to predict.
- The results describe association and prediction. They do not show causation or
  investment profitability, and they are not financial advice.

## References

- Hyndman, R. J., and Athanasopoulos, G.
  [*Forecasting: Principles and Practice*](https://otexts.com/fpp3/), 3rd ed.
- Cboe. [VIX FAQ](https://www.cboe.com/tradable_products/vix/faqs)
- R packages: [rpart](https://cran.r-project.org/package=rpart),
  [randomForest](https://cran.r-project.org/package=randomForest)

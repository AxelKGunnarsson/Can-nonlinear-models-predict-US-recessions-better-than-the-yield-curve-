# Beyond the Inversion: can nonlinear models predict US recessions better than the yield curve?

## The question

A simple probit model on the term spread (the 10-year Treasury yield minus the 3-month Treasury bill rate) is a classic
recession predictor (Estrella and Hardouvelis, 1991). When the spread turns negative, the yield curve is "inverted", and a
recession has usually followed. But from November 2022 to November 2024 the yield curve was inverted every month, and no
recession came.

This project asks: **do nonlinear models forecast US recessions better than a simple yield curve probit, and would they have
avoided the false alarm in 2022-24 without missing earlier recessions?**

## Key findings

- **No clear winner: it is a trade-off.** Models that trust the yield curve less were calmer in 2022-24, but they also gave
  weaker warnings before real recessions.
- **The spread-only probit** gave the strongest warnings before the 2001, 2008-09 and 2020 recessions, but also the largest false
  alarm: 74% in 2022-24.
- **XGBoost** was the calmest in 2022-24 (34%), but 12 months before the 2001, 2008 and 2020 recessions it gave only 9%, 12% and 15%.
- **The two ridge-penalised probits had the lowest log-loss** (0.242 and 0.243, against 0.268 for the spread-only probit). They
  were rarely the best in a single episode, but they never failed badly.
- **A nonlinear spline in the spread did not help.** It was worse without a penalty (log-loss 0.309 against 0.279) and equal with
  one (0.243 against 0.242).

![Predicted recession probabilities for all six models, 1990-2025](images/all_models_over_time.png)

Each line is one model's probability of a recession, shown at the month being predicted (the forecast was made 12 months
earlier). Grey bars are NBER recessions.

| Model | Log-loss | PR-AUC | ROC-AUC | Highest probability 2022-24 |
|---|---|---|---|---|
| Probit, spread only | 0.268 | 0.161 | 0.754 | 0.735 |
| Probit, seven variables | 0.279 | 0.141 | 0.721 | 0.714 |
| Probit, seven variables, ridge | 0.242 | 0.157 | 0.747 | 0.452 |
| Spline-probit | 0.309 | 0.148 | 0.706 | 0.523 |
| Spline-probit, ridge | 0.243 | 0.158 | 0.751 | 0.503 |
| XGBoost | 0.253 | 0.176 | 0.667 | 0.338 |

420 monthly out-of-sample forecasts, 1990-2024. Lower log-loss is better, and higher PR-AUC and ROC-AUC are better. A random
forecast has a PR-AUC of 0.074 and a ROC-AUC of 0.5. The last column is the highest forecast made from July 2022 to December 2024,
none of which was followed by a recession.

## Data

Eight monthly series from FRED, the database of the Federal Reserve Bank of St. Louis:

| FRED code | Series |
|---|---|
| [USREC](https://fred.stlouisfed.org/series/USREC) | NBER-based recession indicator |
| [GS10](https://fred.stlouisfed.org/series/GS10) | 10-year Treasury yield |
| [TB3MS](https://fred.stlouisfed.org/series/TB3MS) | 3-month Treasury bill rate |
| [FEDFUNDS](https://fred.stlouisfed.org/series/FEDFUNDS) | Effective federal funds rate |
| [BAA](https://fred.stlouisfed.org/series/BAA) | Moody's seasoned Baa corporate bond yield |
| [HOUST](https://fred.stlouisfed.org/series/HOUST) | Housing starts |
| [CPIAUCSL](https://fred.stlouisfed.org/series/CPIAUCSL) | Consumer price index, seasonally adjusted |
| [UNRATE](https://fred.stlouisfed.org/series/UNRATE) | Unemployment rate |

The data files are not included in this repository, because the BAA series belongs to Moody's and may not be shared.

## Method

- **Target:** 1 if the US is in an NBER recession 12 months later (NBER, n.d.), otherwise 0.
- **Predictors:** the term spread, its 12-month change, the federal funds rate, the credit spread (Baa yield minus the 10-year
  yield), housing starts growth, inflation and unemployment. The last three are lagged one month, because they are published
  the month after.
- **Six models:** a probit with the spread only (the benchmark), a probit with all seven predictors, the same with a ridge
  penalty, a spline-probit where the spread enters through a natural cubic spline, the same with a ridge penalty, and XGBoost.
- **Tuning:** blocked cross-validation on February 1960 to January 1989 chooses the number of spline knots, the ridge penalty and
  the XGBoost settings. The chosen XGBoost uses trees with one split, so it has no interactions between predictors.
- **Forecasting:** each January from 1990 to 2024, the models are estimated again on all earlier data, with a 12-month gap so that
  the target can't leak into the forecast, and they forecast the 12 months of that year.
- **Evaluation:** log-loss as the main measure, plus PR-AUC and ROC-AUC, overall and for each recession and 2022-24.

## Files

```
├── 01_load.ipynb       reads the eight FRED series and builds the dataset
├── 02_analysis.ipynb   tuning, forecasts, evaluation and figures
├── images/             figures saved by 02_analysis
├── requirements.txt
└── data/               the FRED CSV files (not included)
```

## How to run

1. Install the packages: `pip install -r requirements.txt`
2. Create a folder `data/` and download the eight series above from FRED as monthly CSV files, named by their code
   (for example `data/GS10.csv`). `01_load` reads every CSV file in `data/`, so put no other files there.
3. Run `01_load.ipynb`. It saves `recession_dataset_full.csv`.
4. Run `02_analysis.ipynb`.

FRED revises its data, so a new download can give slightly different numbers.

## Limitations

- Only four recessions in the test period, one of them only partly included and one caused by a pandemic. Small differences
  between the models are therefore uncertain.
- The data is today's revised data, not what was known at the time.
- Recession dates are announced by NBER with a delay.
- Only US data.

## References

Estrella, A. and Hardouvelis, G. A. (1991). The term structure as a predictor of real economic activity. *The Journal of
Finance*, 46(2), 555-576. https://onlinelibrary.wiley.com/doi/10.1111/j.1540-6261.1991.tb02674.x

National Bureau of Economic Research (NBER). (n.d.). Business cycle dating. https://www.nber.org/research/business-cycle-dating

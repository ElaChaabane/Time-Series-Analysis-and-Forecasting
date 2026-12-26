# Time Series Analysis — Two Monthly FRED Series

Statistical analysis, adjustment and ARIMA modelling of two monthly economic indicators
published by the **Federal Reserve Economic Data (FRED)**.

Continuous assessment for the Time Series course, class 4DS (2024–2025), Group PI 4.
Written in **R**, designed to run in **Google Colab**.

---

## What this project does

Two monthly indicators are analysed end to end: a US food-production index and an index of
real-estate construction value. Both are strongly seasonal and non-stationary, so neither can
be modelled directly by an ARMA process. The work answers three questions for each series:

1. **What does the data say?** — descriptive statistics, decomposition, seasonality and
   stationarity tests, and the modelling strategy they justify.
2. **How should the series be adjusted?** — remove trend and seasonality, either by
   deterministic functional forms or by differencing, with formal model selection.
3. **What remains in the residuals?** — identify, estimate, select and validate candidate ARIMA
   structures for what the adjustment leaves behind.

A fourth section goes beyond the assignment: the competing adjustment methods are compared on
**24 months withheld from estimation**, then the winning specification per series is re-fitted
on the full sample to produce a genuine forward forecast.

The defining methodological choice is that **both adjustment routes are carried through all
three phases in parallel** rather than one being picked early:

| | Route A — functional forms | Route B — differencing |
|---|---|---|
| Method | Deterministic trend (possibly segmented) + monthly dummies, by OLS | Regular and seasonal differencing to stationarity |
| Strength | Interpretable trend and seasonal coefficients | No assumption about the shape of the trend |
| Weakness | Extrapolation assumes the last segment persists | Differences are not interpretable |

---

## The data

| Series | FRED code | Period | Obs. | Unit |
|---|---|---|---|---|
| Industrial Production: Food, Beverage & Tobacco | `IPG311A2N` | 1972-01 → 2024-03 | 627 | Index 2017 = 100, not seasonally adjusted |
| Value of real estate constructions | — | 1982-01 → 2015-01 | 397 | Index |

Both are monthly, complete and regular: no missing values, no duplicated dates, no calendar
gaps. The notebook reads the **raw FRED exports** and performs every cleaning step in code, so
no manual spreadsheet preparation is required to reproduce the analysis.

The files are small (50 KB in total) and included in this repository under `G4-F/G4-F/`.

---

## How to run it

### Google Colab (recommended)

1. Open <https://colab.research.google.com> → `File` → `Upload notebook` → select
   `Times_Series_Assesment.ipynb`.
2. **Switch the runtime to R:** `Runtime` → `Change runtime type` → **Runtime type: R** →
   `Save`. This step is mandatory — on a Python runtime every cell fails.
3. Open the file browser (folder icon, left sidebar) and upload the two Excel files from
   `G4-F/G4-F/` so they land in `/content/`. **Keep their filenames exactly as they are**,
   including the double space in `Industrial Production food  S C11.xlsx`.
4. `Runtime` → `Run all`.

Section 1.3 prints the resolved path of each file it loaded. If a file is missing, the error
message lists every directory that was searched.

Expect a few minutes: the notebook installs any missing CRAN packages on a cold runtime, and
sections 4.3 and 4.5 each fit roughly 60 candidate models per series.

### Locally, with Jupyter and an R kernel

```bash
# from the repository root, so the notebook finds G4-F/G4-F/
jupyter notebook "Times_Series_Assesment.ipynb"
```

### Requirements

This is an R project — there is no Python component, and therefore no `requirements.txt`.
The notebook installs what is missing automatically; to set up an environment by hand:

```r
install.packages(c("readxl", "tseries", "forecast", "strucchange", "lmtest", "zoo"),
                 repos = "https://cloud.r-project.org")
```

| Package | Used for |
|---|---|
| `readxl` | Reading the two `.xlsx` inputs |
| `tseries` | ADF, KPSS, Phillips–Perron, Jarque–Bera tests |
| `forecast` | `Arima`, `auto.arima`, `forecast`, `ndiffs`/`nsdiffs`, Box–Cox, Fourier terms, benchmarks |
| `strucchange` | `breakpoints()` — structural-break estimation |
| `lmtest` | Durbin–Watson test |

Authored against **R 4.3.0**. `set.seed(42)` is set; every model is deterministic given the
data, so a correct run reproduces the reported figures exactly.

---

## Repository structure

```
.
├── README.md                                       # this file
├── CLAUDE.md                                       # full technical documentation
├── .gitignore
├── Times_Series_Assesment.ipynb                    # the analysis — run this
└── G4-F/G4-F/
    ├── Industrial Production food  S C11.xlsx      # raw FRED export
    └── value of real estate constructions.xlsx     # raw export
```

`Times_Series_Assesment.ipynb` is the authoritative notebook. **`CLAUDE.md`** documents the
project in depth — assignment requirements, dataset structure verified cell by cell, the full
methodology, Colab details, and known limitations. Start there if you intend to modify
anything.

Notebook sections map to the work as follows:

| § | Content |
|---|---|
| 1 | Setup, data loading, quality audit, 24-month hold-out |
| 2 | **Phase 1** — statistical and graphical analysis; modelling strategy |
| 3 | **Phase 2** — adjustment by functional forms and by differencing, with model selection |
| 4 | **Phase 3** — residual analysis and ARIMA identification, estimation, selection, validation |
| 5 | Out-of-sample validation and forecasting |
| 6 | Conclusion |

---

## Findings

**Phase 1.** Both series are strongly seasonal (ANOVA F ≈ 287 and ≈ 138, p < 10⁻¹¹⁹) and
non-stationary, with ADF and KPSS agreeing — the strong form of that conclusion, since the two
tests have opposite null hypotheses. Testing the variance–level relationship rather than
assuming a decomposition separated the two series: food production is **additive**
(corr(annual mean, annual sd) ≈ 0.07, not significant; Box–Cox λ ≈ 0.75) and was modelled on its
original scale, while real-estate construction is **multiplicative** (corr ≈ 0.82, p ≈ 10⁻⁸;
λ ≈ 0.16) and was modelled in logarithms.

**Phase 2.** Among six nested functional forms, a **segmented trend with monthly dummies**
minimised both AIC and BIC for each series, with breaks estimated — not assumed — at Nov 1998
and Nov 2007 for food, and Feb 1989, Mar 2001 and Oct 2005 for real estate. The differencing
route selected `d = 1, D = 1, s = 12` for both, confirmed by ADF and KPSS and by minimising the
standard deviation, which rules out over-differencing. The decisive result: **every one of the
twelve specifications left strongly autocorrelated residuals** (Durbin–Watson p ≈ 0), which is
what makes Phase 3 necessary rather than optional.

**Phase 3.** Candidate orders were read from the ACF and PACF of the adjustment residuals
*before* any automatic search, then confirmed by an exhaustive BIC search over the identified
region. The retained models are `ARMA(1,1)(1,1)[12]` for the food residuals and `ARMA(1,1)` for
the real-estate residuals — 2 to 4 coefficients each — both passing Ljung–Box (p ≈ 0.31 and
0.73) and ARCH-LM (p ≈ 0.13 and 0.17). An unconstrained `auto.arima` search was used only to
corroborate the manual identification, not to replace it.

**Validation on 24 withheld months (RMSE).**

| Series | Route A | Route B | Seasonal naive | Naive |
|---|---|---|---|---|
| Food production | **2.72** | 4.62 | 2.04 | 4.81 |
| Real estate | 15.97 | **6.32** | 12.17 | 27.67 |

Three results worth stating plainly:

- **No single adjustment method dominates.** Route A is better for food production, Route B for
  real estate. The choice depends on whether the trend is a persistent deterministic feature or
  a succession of cycles whose latest segment says nothing about the future.
- **Route A's weakness is extrapolation, not fit.** It had by far the best in-sample criteria
  yet the worst 24-month error for real estate, because it projects the final estimated segment
  forward indefinitely.
- **For food production the seasonal naive benchmark wins over 24 months** (2.04 vs 2.72),
  although Route A beats it over 12 (1.13 vs 1.38). This is reported rather than omitted: a
  model should not be preferred to a trivial benchmark it does not actually beat, and the
  comparison identifies the horizon beyond which the fitted models lose their advantage.

**Known limitations.** Residual normality is rejected in both cases, driven by heavy tails
traceable to genuine shocks (April 2020 for food, November 2005 for real estate); these were
retained rather than removed. Point forecasts remain valid, but Gaussian prediction intervals
are too narrow in the tails and are reported as indicative. The Route B models show significant
ARCH effects, so a GARCH error structure would be the appropriate extension — recorded as out of
scope rather than implemented.

---

## Data source

Both series are published by the Federal Reserve Economic Data (FRED), Federal Reserve Bank of
St. Louis — <https://fred.stlouisfed.org>. The food series is `IPG311A2N`.

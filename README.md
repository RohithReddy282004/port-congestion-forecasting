# Forecasting Containership Congestion at the Ports of Los Angeles & Long Beach

**MS Business Analytics capstone, University of North Texas (DSCI 5260, Fall 2026)** · Team of 5 · CRISP-DM

> Can free, public vessel-tracking data warn terminals, truckers and warehouses a day ahead that ships will be stuck waiting at anchor?

![Daily ships waiting](images/daily_ships_waiting.png)

## Results at a glance

| Metric | Result |
| --- | --- |
| Data processed | ~200 GB raw AIS (2024–2025), 5.19M position reports, 1,114 large containerships → 664 model-ready days |
| Best next-day model | XGBoost (AIS + weather + BTS features): test MAE **0.99 ships**, ~6% better than the best baseline |
| Busy-day accuracy | Error on busy days cut from 1.90 to **1.59 ships** (Diebold-Mariano p = 0.045) |
| Early-warning flag | Caught **82%** of busy days (23 of 28) one day ahead |
| Uncertainty | 80% prediction interval covered the actual count on 97% of test days |
| Business value | ~$77.5K saved over the 6-month test period, **~$160K/year** for a mid-sized drayage fleet (illustrative costs) |

## Business problem
The LA–Long Beach complex handles about 31% of U.S. container movements. When every berth is full, ships wait in San Pedro Bay and costs ripple out to terminal operators, drayage (trucking) companies and warehouses, who all plan 1 to 7 days ahead but today react only after congestion appears.

## Data
| Source | Content | Role |
| --- | --- | --- |
| [MarineCadastre.gov AIS](https://marinecadastre.gov/ais/) | Daily vessel position files (MMSI, time, lat/lon, speed, status, type, length) | Builds the daily waiting-ship count and port-activity features |
| [BTS Supply Chain & Freight Indicators](https://data.bts.gov) | Weekly "Containerships awaiting berths" | Validation benchmark and lagged feature |
| [Open-Meteo](https://open-meteo.com) | Daily wind, gusts, precipitation | Weather features |

## Approach
1. **Data engineering (Python, Google Colab):** resumable daily pipeline filtered 731 AIS files to the bay; a ship stopped 30+ minutes outside the inner harbor or at anchor counts as waiting.
2. **Exploration:** near-Poisson daily count (mean 2.43, max 9); short memory (lag-1 ACF 0.55, fades within 3–5 days); monthly but no weekday seasonality (Kruskal-Wallis).
3. **Feature engineering:** 43 features in seven groups: lags, rolling stats, arrivals/departures, berth occupancy, weather, calendar, long trend; publication delays respected so there is no leakage.
4. **Modeling:** Poisson & Negative Binomial GLMs, Ridge, SARIMAX, Random Forest, XGBoost and a top-3 ensemble vs. persistence and moving-average baselines; time-ordered train/validation/test split plus 5-fold time-series CV.
5. **Evaluation:** MAE, R², Diebold-Mariano tests, prediction-interval coverage, SHAP and permutation importance, cost-based threshold analysis.

![Feature importance](images/feature_importance.png)
![Next-day forecast](images/next_day_forecast.png)

## Recommendations
- Publish a next-day forecast by 7 a.m. with an expected range and a watch flag for low-cost preparation (schedule checks, provisional gate slots).
- Use the 7-day moving average for weekly planning (no model beat it beyond one day).
- Keep SARIMAX as a fallback, review errors weekly, retrain monthly, and re-validate the AIS count against BTS quarterly (r = 0.52 today).

## Tools
Python · pandas · NumPy · scikit-learn · XGBoost · statsmodels (SARIMAX) · SHAP · Google Colab · CRISP-DM

## Files
- [`docs/final_report.pdf`](docs/final_report.pdf): full team report

**Team:** Sai Ritesh Dandu, Sneha Mishra, Rojan Shrestha, Rohith Reddy Munagala, Varun Kumar Chetukuri

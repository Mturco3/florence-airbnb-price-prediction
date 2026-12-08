# Pricing a Night in Florence

> Predicting the nightly asking price of Airbnb listings in Florence from their size, location, amenities and reputation, to give a host a reference price.

![Python](https://img.shields.io/badge/python-3.13-blue) ![scikit-learn](https://img.shields.io/badge/scikit--learn-1.6.1-orange)

## TL;DR
- **Problem:** a host in Florence has to choose a nightly price without knowing what similar properties ask.
- **Approach:** cleaning of the Inside Airbnb Florence snapshot (13,571 listings), feature engineering (bathrooms, amenities, distance from the Duomo), then a baseline, a linear regression, a decision tree and a Random Forest evaluated on a held-out test set and with 5-fold cross-validation.
- **Result:** the Random Forest has a test MAE of **€62.6** per night against €94.2 for the baseline (about one third less error), with R² 0.51 and a median percentage error of about 20%.
- **Stack:** Python, pandas, NumPy, matplotlib, scikit-learn, Jupyter, LaTeX.

## Demo
The full analysis is in the [notebook](notebooks/florence_airbnb_prices.ipynb), the written results are in the [report](report/report.pdf) (5 pages) and the summary is in the [presentation](presentation/presentation.pdf) (10 slides).

![Actual vs predicted price of the Random Forest on the test set](Images/actual_vs_predicted_rf.png)

## Data
- **Source:** [Inside Airbnb](https://insideairbnb.com/get-the-data/), `listings.csv` for Florence, scraped on 20–21 September 2026 (13,571 listings, 90 columns). Inside Airbnb data is released under the CC BY 4.0 license.
- **Target:** `price`, the nightly asking price. It is the total of a short-stay quote starting on the first available date of each listing, divided by the number of nights, so prices refer to different dates (86% to September or October 2026).
- **Not in the repo:** the data file is not committed. Download `listings.csv` for Florence from Inside Airbnb and put it in `data/listings.csv`. Inside Airbnb only keeps the latest snapshots on its website, so a newer file will give slightly different numbers.

## Approach
1. **Cleaning:** price converted from text to a number, 1,423 listings without a price dropped (67% of them have no free night in the next year, against 3% of the others), and 244 extreme prices removed by keeping the 1st–99th percentile (€54–1,189). 11,904 listings are left.
2. **Leakage control:** estimated revenue, the price quote amounts and the availability columns are never used as predictors, because they are computed from the price or depend on it. Missing values are filled with medians of the training set only.
3. **Features:** number of bathrooms and a shared-bathroom flag from the text, number of amenities and four amenity flags, distance in km from the Duomo, superhost and has-reviews flags, and dummy variables for room type and neighbourhood (24 variables in total).
4. **Models:** a median baseline, linear regression, a decision tree (depth 6, at least 20 listings per leaf) and a Random Forest (100 trees, at least 3 listings per leaf), with an 80/20 split and `random_state=42`.

## Results
Test set of 2,381 listings, MAE as main metric because a host understands the error in euros.

| Model | MAE train (€) | MAE test (€) | RMSE test (€) | R² test | 5-fold CV MAE (€) |
|---|---|---|---|---|---|
| Baseline (median) | 95.6 | 94.2 | 152.5 | −0.08 | - |
| Linear regression | 73.1 | 70.8 | 111.7 | 0.42 | 73.3 |
| Decision tree | 70.1 | 71.3 | 112.4 | 0.41 | 73.4 |
| **Random Forest** | 36.3 | **62.6** | 102.3 | 0.51 | 64.4 |

- The Random Forest is the best model on every metric and in each of the 5 folds. Its training error is much lower than its test error, so it partly overfits.
- The number of bathrooms (34% of the importance) and the distance from the Duomo (17%) drive the predictions. In the linear regression an extra bathroom is associated with about +€65 per night and each km from the Duomo with about −€25.
- The error depends on the price level. The median percentage error is about 15–17% between €150 and €400, 32% below €150 (where the model overestimates) and 27% above €400 (where it underestimates by about €150 on average).

## How to run
```bash
git clone https://github.com/Mturco3/florence-airbnb-price-prediction.git
cd florence-airbnb-price-prediction
python -m venv .venv
.venv\Scripts\activate          # on macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
# put listings.csv in data/ (see Data)
jupyter nbconvert --to notebook --execute --inplace notebooks/florence_airbnb_prices.ipynb
```
The notebook stops with a clear message if `data/listings.csv` is missing, and saves its charts in `Images/`. The report is compiled with `latexmk -pdf report.tex` inside `report/`.

## Project structure
```
data/                 # listings.csv (not committed)
notebooks/            # florence_airbnb_prices.ipynb, the full analysis
Images/               # charts saved by the notebook
report/               # report.tex and the compiled report.pdf
presentation/         # presentation.pdf, the 10-slide summary
requirements.txt
```

## Limitations and next steps
- The data are one snapshot in which each price refers to a different date, so the model predicts a typical early-autumn asking price and does not capture seasonality.
- The target is the asking price, not the price actually paid.
- Variables such as the quality of the photos, the furnishing or the view are not available, which is the main reason why expensive listings are underestimated.
- The model only covers listings priced between €54 and €1,189, and the model parameters were not tuned.
- Next steps: predict the logarithm of the price, combine quarterly snapshots to include seasonality, and tune the models with cross-validation.

## Authors
Group 19, BM04BIM Big Data Management and Analytics, Rotterdam School of Management, Erasmus University, 2026–27: [TEAM MEMBERS].

## License
No license has been chosen yet, so all rights are reserved.

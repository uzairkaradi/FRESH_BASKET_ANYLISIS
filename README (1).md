# Fresh Basket: Customer Retention and Data Readiness Analysis

An analysis of customer data for Fresh Basket, a grocery retail business serving Indian cities. The project cleans and profiles the data, measures churn, identifies data quality gaps and proposes a 12-week action plan.

## Objectives

- Clean and standardise the raw customer data
- Profile customers by city, membership tier, category and demographics
- Measure churn and identify high-value customers
- Assess whether the data is reliable enough to support decisions

## Dataset

10,000 records with 22 fields covering demographics, purchases, engagement and service history. After removing duplicate IDs, 9,900 unique customers remain. The data file (`customers.csv`) is not included in this repository.

## Key findings

| Metric | Result |
|---|---|
| Churn rate | 28.38% (2,810 of 9,900) |
| Orders per customer | Mean 8.6, median 9 |
| Average order value (currency unconfirmed) | Mean 1,852, median 1,645 |
| Top 20% by lifetime value | 1,980 customers at 23,657 or more |
| Membership tiers | Silver 60.9%, Gold 29.8%, Platinum 9.4% |

- Churned and retained customers place a similar number of orders.
- Average order value looks similar across membership tiers.
- Cities and product categories are evenly spread.

## Known limitations

- 6,626 records (66.9%) have no parsed signup date because of mixed date formats.
- Invalid ages and order counts are flagged, but not fully corrected.
- Some gender, city and segment labels are still inconsistent.
- Unrecognised churn codes are counted as "No", so churn may be understated.
- Churn drivers have not yet been analysed.
- Some summary text in the notebook quotes 26.66% or 29.54% churn. The reconciled figure is 28.38%.

## Repository contents

| File | Description |
|---|---|
| `fesh_market.ipynb` | Cleaning, analysis and visualisations |
| `fesh_market.py` | Script export of the notebook |
| `Fresh_Basket_Business_Report.pdf` | Business report |
| `Fresh_Basket_Executive_Presentation.pptx` | Six-slide executive presentation |

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, Google Colab

## How to run

1. Open `fesh_market.ipynb` in Google Colab.
2. Upload your copy of `customers.csv` to `/content/`.
3. Run the cells in order.

## Next steps

- Parse all date formats and correct invalid values
- Define churn, new customer and lifetime value
- Compare churn with service, engagement, segment and acquisition fields

## Authors

Mohammed Uzair Karadi and Akshata

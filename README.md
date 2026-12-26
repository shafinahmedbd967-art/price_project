# Bangladesh Market Price Spread: Analysis and Data Audit

Can we detect days when retail prices in Bangladesh are unusually high compared with wholesale prices?

I built an alert model to find out. It lost to a simple baseline, so I audited the data. The audit found long stretches of frozen prices and identical retail and wholesale values, which make this dataset unsuitable for reliable spread alerts.

> This is a practice project. An alert marks an unusual value in the data. It is not evidence of market manipulation.

![Retail-wholesale spread over time](images/spread_over_time.png)

## Data

[AgriPriceBD](https://data.mendeley.com/datasets/bkmxnrn3hn) (DOI: 10.17632/bkmxnrn3hn.1, CC BY 4.0) has daily wholesale and retail prices for chickpea, cucumber, garlic, green chilli and sweet pumpkin, from July 2020 to June 2025. Its authors extracted the prices from government market monitoring PDFs.

After removing 4 rows with zero prices, 8,891 rows remain.

## Method

1. **Spread:** `(retail - wholesale) / wholesale * 100`, using the midpoint of the minimum and maximum prices.
2. **Expected spread:** gradient boosting on season, Ramadan, wholesale price changes and the median spread of the previous 90 rows.
3. **Alert limit:** a split conformal upper limit for each product.
4. **Evaluation:** a split by date (60% train, 20% calibration, 20% test), compared with the 90-row median alone.
5. **Audit:** checks for unchanged prices, zero spreads and long identical runs.

## Results

| Approach | Mean absolute error (percentage points) |
|---|---|
| 90-row median (baseline) | **6.75** |
| Gradient boosting | 10.30 |

## What the audit found

- **Frozen prices:** all four garlic prices stay identical for 204 days in a row (14 Nov 2021 to 5 Jun 2022). Chickpea has a run of 190 days.
- **Shared freezes:** chickpea, cucumber and garlic are all frozen from 23 Aug to 3 Oct 2023, which suggests filled gaps rather than real observations.
- **Zero spreads:** retail equals wholesale on 83% of green chilli days and 50% of sweet pumpkin days in 2024.
- **Near-constant markups:** in 2022, 94% of garlic days and 91% of cucumber days are within 1 percentage point of that year's median spread.
- **A change in pattern:** cucumber's median spread moves from 25% in 2023 to 53% in 2024, so older data is a poor guide to newer data.

The cause is not confirmed. That would require comparing the rows with the original PDFs.

## Run it

1. Download the dataset and put the CSV files in a folder named `data` next to the notebook.
2. Open `price_spread_alert.ipynb` in VS Code or Jupyter.
3. Select a Python kernel and choose **Run All**. The first cell installs the packages.

Without CSV files, the notebook runs on synthetic demo data.

## Files

| File | Contents |
|---|---|
| `price_spread_alert.ipynb` | Full analysis, model and audit |
| `data_audit.csv` | Audit results by product and year |
| `images/` | Chart used in this README |

## What I learned

- Compare every model with a simple baseline.
- Check data quality before interpreting alerts.
- A published dataset still needs its own audit for a new use.

## Credit

Data: AgriPriceBD, Mendeley Data, version 1, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Prices were converted to spreads, spelling variants of green chilli were merged, and zero-price rows were removed.

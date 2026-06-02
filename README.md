
# Uber Data Analysis — Dataset & Dashboard

## Project Overview

This workspace contains an Uber dataset snapshot and dashboard assets for exploratory analysis and visualization. The analysis focuses on trip-level metrics, pricing, availability/driver supply signals, and regional comparisons. The primary folders are `DATASET/` (raw data) and `DASHBOARD/` (visual assets and exports).

## Project Structure

- `DATASET/`: Original and processed dataset files (CSV / Parquet)
- `DASHBOARD/`: Dashboard files, screenshots, and export assets

Use this structure to store cleaned outputs and dashboard-ready files for Looker Studio, Power BI, or Tableau.

## Typical Fields (example data dictionary)

- `trip_id` — unique trip identifier
- `pickup_datetime`, `dropoff_datetime` — timestamps (timezone-aware when possible)
- `pickup_location`, `dropoff_location` — location identifiers or lat/lon
- `passenger_count` — number of passengers
- `trip_distance` — distance traveled (km or miles)
- `fare_amount`, `tip_amount`, `total_amount` — fare components
- `currency` — currency code (USD, EUR, etc.)
- `vendor_id` / `vehicle_type` — provider and vehicle category
- `driver_id` — anonymized driver identifier
- `surge_multiplier` — pricing surge factor
- `availability_status` — driver availability or dispatch status

Adjust the dictionary to match the CSV header in `DATASET/`.

## Cleaning & Preparation Notes

- Parse `pickup_datetime` and `dropoff_datetime` as datetimes and normalize timezones.
- Convert numeric fields (`trip_distance`, `fare_amount`, `tip_amount`, `total_amount`, `surge_multiplier`) to numeric types, coercing errors.
- Geocode or normalize `pickup_location`/`dropoff_location` to consistent identifiers (lat/lon or administrative areas).
- Handle missing or anomalous values (zero distances, negative fares, extreme surge multipliers).
- Deduplicate on `trip_id` and resolve partial duplicates by timestamp.
- Aggregate or sample large datasets before dashboarding to keep interactive performance acceptable.

## Quick Start (Python / pandas)

1. Install recommended packages:

```powershell
pip install pandas jupyterlab pyarrow geopandas
```

2. Example cleaning snippet:

```python
import pandas as pd

df = pd.read_csv(r"DATASET/uber_trips.csv", parse_dates=['pickup_datetime','dropoff_datetime'], low_memory=False)
num_cols = ['trip_distance','fare_amount','tip_amount','total_amount','surge_multiplier']
for c in num_cols:
    if c in df.columns:
        df[c] = pd.to_numeric(df[c], errors='coerce')

df = df.drop_duplicates(subset=['trip_id']) if 'trip_id' in df.columns else df
print('rows, cols:', df.shape)
print(df.groupby(df['pickup_datetime'].dt.date)['trip_id'].nunique().head())
```

## Suggested Analyses / Dashboards

- Volume & demand: trips per hour/day by region
- Pricing analysis: average fare, median fare, tip behavior by region and time
- Supply signals: driver availability, canceled trips, and surge occurrences
- Trip characteristics: distance distributions, trip duration, speed estimates
- Regional comparisons: city/region-level KPIs and heatmaps

## Outputs

- Place cleaned CSV/Parquet outputs in `DATASET/cleaned/` for dashboard ingestion.
- Export static dashboard images or interactive embeds to `DASHBOARD/`.

## Next Steps I can take

- Generate a Jupyter notebook with data cleaning and EDA for the Uber dataset.
- Produce a cleaned sample (CSV or Parquet) from a provided raw file in `DATASET/`.
- Scaffold a Looker Studio / Power BI CSV export ready for dashboard import.

Tell me which next step you'd like me to do, and if you want the notebook or cleaned sample, point me to the filename in `DATASET/`.


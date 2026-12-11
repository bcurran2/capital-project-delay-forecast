# Capital Project Delay Forecast

Forecasting how late New York City capital construction projects finish, as a P50 estimate with a P80/P90 range, using the City's public Capital Projects Dashboard data.

**Status:** work in progress. Data cleaning, the forecast and the backtest are done; charts and the full write-up are next.

## Data

NYC Open Data, Capital Projects Dashboard:
- Capital Projects Dashboard - Citywide Schedule History and Variance (`95tx-snak`)
- Capital Projects Dashboard - Citywide Budget and Schedule (`fb86-vt7u`)

Raw files aren't committed. The data is updated over time; results in the notebook reflect files downloaded on Dec 11, 2026. To download them:

```
mkdir -p data/raw
curl -L -o data/raw/schedule_history.csv "https://data.cityofnewyork.us/api/views/95tx-snak/rows.csv?accessType=DOWNLOAD"
curl -L -o data/raw/budget_schedule.csv "https://data.cityofnewyork.us/api/views/fb86-vt7u/rows.csv?accessType=DOWNLOAD"
```

## Run it

```
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Then open `notebooks/01_delay_forecast.ipynb`.

## Credits

Code written with help from Claude (Anthropic). I designed the analysis, checked each step against the data, and validated the results.
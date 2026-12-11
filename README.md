# Capital Project Delay Forecast

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bcurran2/capital-project-delay-forecast/blob/main/notebooks/01_delay_forecast.ipynb)
[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/bcurran2/capital-project-delay-forecast/main?labpath=notebooks/01_delay_forecast.ipynb)

**Try it:** open the notebook in Colab or Binder and choose **Run all**. Code cells are collapsed; expand any cell to see its code.

How late do New York City capital construction projects finish compared with their forecast completion dates? This project measures that from the City's public Capital Projects Dashboard data and turns it into a forecast: a P50 (median) delay with a P80/P90 range, grouped by the phase a project was in when it was forecast. The forecast was backtested against later projects.

![How long after the forecast date projects finish](images/delay_after_forecast.png)

![Forecast delay ranges by project phase](images/forecast_ranges_by_phase.png)

## Key Findings

- **70% of projects finished after their first forecast completion date.** The median project finished **242 days late**, and 1 in 5 finished **729 or more days late**. *(729 projects, May 2023 to May 2026 reports.)*
- **Phase at the time of forecast matters most.** Projects already in construction had a median delay of **121 days** (P80 565, P90 801). Projects forecast before construction started (procurement, design, pre-design) had a median of **480 days**, and their P80 and P90 are past what three years of data can measure.
- **Agency forecast dates held 30% of the time overall:** 41% for projects in construction, 19% for pre-construction projects.
- **Results vary widely by agency.** Parks (DPR) finished close to its forecasts (median 4 days early, 39% late). NYPD, DEP and FDNY projects were late 93-95% of the time.
- **A single citywide forecast breaks when the project mix changes.** In the backtest, one overall P50 held for only 39-42% of later projects instead of 50%. Separate forecasts by phase stayed on target.

## How It Works

### Data

NYC Open Data, Capital Projects Dashboard:
- **Citywide Schedule History and Variance** (`95tx-snak`): one row per project per reporting period, with the completion date marked Forecast or Actual. 22,464 rows, 3,661 projects, 10 reporting periods (May 2023 to May 2026).
- **Citywide Budget and Schedule** (`fb86-vt7u`): budget and phase details per project, used for budget size and to check what "Actual" means.

### Measuring Delay

- **Baseline:** the first forecast completion date a project reported in this data.
- **Actual:** the completion date once a project is reported as Actual. This is the end of construction; it matches the budget file's Actual Construction End for 620 of 635 projects.
- **Delay** = actual date minus baseline date, in days.

### Including Projects That Haven't Finished

Looking only at finished projects gives a misleading picture. A project forecast in 2023 to finish in 2027 only appears as "finished" in this data if it finished early; the ones running late are still open. Among the 714 finished projects, only 47% finished late and the median finished on its forecast date. The bias shows most for long-range forecasts: forecasts made 2-3 years out look late only 17% of the time when open projects are left out.

To correct for this:
- The analysis uses a **cohort** of projects whose baseline date was at least one year before the last report (729 projects: 508 finished, 221 still open). Every project had at least a year to show up late.
- Open projects are kept. Each is known to be **at least** a certain number of days late, even though its finish date isn't known yet.
- Percentiles come from **Kaplan-Meier** estimation, the standard method for data where some outcomes aren't known yet. It was checked against plain percentiles on finished projects only, where both must agree.
- Completions take time to show up in the data (median 90 days, P90 206 days). Each open project's "at least" number is reduced by 206 days so a project that has finished but isn't recorded yet isn't counted as later than it is.

A percentile shown as **">X days"** means the data can't measure it yet: fewer than 10 projects remain beyond that point. Groups with fewer than 30 projects aren't reported.

### Forecast and Backtest

The forecast groups projects by phase at the time of forecast: **Construction** or **Pre-Construction** (procurement, design and pre-design). To test it, forecasts were built from projects with earlier baseline dates (on or before June 30, 2024; 365 projects) and scored on projects with later ones (359 projects).

| Group | Forecast P50 | Later projects within P50 | Forecast P80 | Later projects within P80 |
| --- | --- | --- | --- | --- |
| Construction | 121 days | 50% | 563 days | 67-98% |
| Pre-Construction | 398 days | 33-77% | not measurable | n/a |
| All projects, one forecast | 161 days | 39-42% | 651 days | 52-98% |

Ranges appear where some later projects are still open and their outcome against the forecast isn't known yet. A range that contains the target (50% or 80%) is consistent with the data so far. The single overall P50 misses its target because the later projects include far more pre-construction projects than the earlier ones did.

## Data Decisions

- PIDs are read as text, so IDs like `72` don't turn into `72.0` and fail to join across files.
- One forecast date with the year 3026 (a typo for 2026) is treated as blank.
- Budget rows without a PID are linked to a project through their FMS ID when that ID belongs to exactly one project (3,355 rows).
- Where a budget line appears more than once in the same period with different amounts, the largest amount is used. Adding them instead wouldn't move any of the 729 cohort projects into a different budget size group.
- Excluded: projects first reported as already finished (no forecast to measure against), forecasts already in the past when reported, 3 cancelled projects, and 21 projects that left the data without being reported finished.
- 159 of 667 finished projects still had a forecast date reported after they had already finished. This is consistent with normal reporting lag and doesn't explain the early finishes, so these projects stay in.

## Limitations

- The data covers three years of reports. The baseline is the first forecast visible in that window, which for older projects isn't their original plan.
- Pre-Construction forecasts rest on fewer finished projects and are the least certain. P90 can't be measured yet for most groups.
- NYC updates this data over time. This repo includes the files downloaded on December 11, 2026, so the notebook reproduces the results above.

## Repository

```
notebooks/01_delay_forecast.ipynb   analysis, forecast, backtest and charts
data/raw/                           data snapshot (downloaded Dec 11, 2026)
images/                             charts used in this README
requirements.txt                    Python packages
```

## Run It Locally

```
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Then run `notebooks/01_delay_forecast.ipynb` from top to bottom.

To use newer data instead of the included snapshot, download fresh copies over the files in `data/raw/` (results will differ from the README):

```
curl -L -o data/raw/schedule_history.csv "https://data.cityofnewyork.us/api/views/95tx-snak/rows.csv?accessType=DOWNLOAD"
curl -L -o data/raw/budget_schedule.csv "https://data.cityofnewyork.us/api/views/fb86-vt7u/rows.csv?accessType=DOWNLOAD"
```

## Credits

Code written with help from Claude (Anthropic). I designed the analysis, checked each step against the data, and validated the results.
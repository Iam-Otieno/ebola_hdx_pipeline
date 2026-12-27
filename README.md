# DRC Bundibugyo Ebola Tracker

An automated pipeline and dashboard that track confirmed Ebola cases and deaths in the Democratic Republic of the Congo during the 2026 Bundibugyo outbreak.

**Live dashboard:** [https://drc-ebola-bundibugyo-hdx-pipeline.streamlit.app/]

## The problem

- very incidence of ebola outbreak creates a risk of a potential global outbreak, with regional neighbours being utterly exposed.
- This dashboard provides a weekly survaillace to WHO, regioanl health miistries and bodies, and the general public with a trusted source of updates for case tracking and preparedness.
- The regional cases analysis provides insights into differentiated cases burdens, leading to intelliegent resource deployment for the DRC government,NGOs and the WHO.

## How it works

```
HDX dataset (OCHA DRC)  ->  pipeline.py  ->  Excel workbook  ->  app.py (Streamlit dashboard)
```

1. **Extract:** `pipeline.py` downloads the latest "République démocratique du Congo : Cas et Décès d'Ebola" dataset from the Humanitarian Data Exchange (HDX).
2. **Transform:** it calculates daily change, the 7-day average growth, and data quality flags for each location.
3. **Load:** it writes the results to the `Processed Data` tab of the workbook and updates the headline figures on the `Executive Summary` tab.
4. **Schedule:** a GitHub Actions workflow (`.github/workflows/pipeline_cron.yml`) runs this every day at 00:00 UTC (03:00 East Africa Time) and commits the updated workbook.
5. **Display:** `app.py` reads the processed data and shows it as a Streamlit dashboard.

## How the numbers are calculated

The source data contains a **national total** (`location_level` 0) and **health zone** rows (`location_level` 3). Headline figures and the trend line use the national row only. Adding the zones on top of it would count every case twice. The location filter and bar chart use health zones only.

- **Confirmed cases and deaths:** cumulative totals as reported.
- **Case fatality rate:** confirmed deaths divided by confirmed cases.
- **7-day velocity:** change in confirmed cases over 7 days, divided by 7.

## Data quality checks

Each record is flagged when:
- the cumulative count goes **down** compared with the previous report (a downward revision), or
- there is a **gap of more than one day** since the previous report for that location.

## What the data shows

1. As of Dec 27, 20026, the total Confirmed Cases stand at 13,759 (+413 (7-day growth)) with Confirmed Deaths standing at 6,917 which is a Case Fatality Rate (CFR) of 50.3%.
2. The most affected affected region is Bunio, with 2315 confirmed cases, with regions such Ango and Goma being the least affected, with 1 confirmed case each.

## Limitations

- Figures are **reported** confirmed cases. They lag behind real infections and depend on testing capacity.
- Health zone deaths do not add up to the national death total in the source data, so zone figures should be read as indicative.
- Reporting gaps and downward revisions occur in the source. They are flagged, not corrected.
- The data is cumulative snapshots, so a missed report shows as a flat line followed by a jump.
- **The Dashboard, Time Series and Location Analysis tabs in the Excel workbook are an earlier manual snapshot** and are not updated by the pipeline. The Streamlit app is the live view.

## Run it locally

```
pip install -r requirements.txt
python pipeline.py
streamlit run app.py
```

## Data source and licence

Data: OCHA DRC dataset on HDX, https://data.humdata.org/dataset/republique-democratique-du-congo-cas-et-deces-d-ebola. Check the dataset page for its licence and terms before reuse.

Code: MIT licence, see `LICENSE`.

Author: John Otieno

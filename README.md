# Crop Calendar Climate Shift Analyser

**Has Malawi's planting season shifted since 1990?** This project works out the onset-of-rains date for each area of Malawi in every season from 1990/91 to 2023/24, then tests whether those dates have moved later or earlier. The committed synthetic data covers Malawi's 28 districts.

> **Note on the data in this repo:** the CSV files committed in `data/processed/` and `outputs/tables/` come from **synthetic data** (`"data_source": "synthetic"` in `data/processed/metadata.json`). The synthetic generator builds in a delay of 0.2 to 0.7 days per year on purpose so that the pipeline can be tested from start to finish. The trend numbers in these files are therefore not findings about Malawi's climate. To get real results, download CHIRPS and run the full pipeline (see below).

## What it does

- Downloads CHIRPS v2.0 daily rainfall files, one per year (`01_download_chirps.py`). The Malawi bounding box is applied later, in `02_extract_oor_dates.py`.
- Works out the onset of rains for each area and season, using GADM level 2 boundaries (`02_extract_oor_dates.py`). The code calls these areas districts, but GADM level 2 for Malawi has 256 units below district level; the 28 districts are GADM level 1.
- Writes a clean CSV for R, adding region, decade and approximate calendar date columns. If no real onset data is found, it generates synthetic data instead (`03_export_for_r.py`).
- Fits a linear regression, Sen's slope and a Mann-Kendall test for each district, and summarises the results by region and decade (`04_trend_analysis.R`).
- Draws ggplot2 figures: regional time series, a district shift map, decade box plots, a significance scatter plot and a national anomaly chart with El Niño and La Niña years marked (`05_visualisations.R`).
- Shows the results in a Streamlit dashboard with region, district and year filters, plus a trend table you can download as CSV (`dashboard/app.py`).
- Builds a Quarto report (`report/report.qmd`) that turns the same tables and figures into HTML or PDF.

## Onset-of-rains definition

The onset of rains is the first day, from 1 October onwards, when:

- at least 25 mm of rain falls over 3 consecutive days, and
- there is no dry spell longer than 10 days in the next 20 days (a dry day is one with less than 1 mm).

The code and the report call this the FAO/FEWS NET definition. A trend counts as significant when the Mann-Kendall p-value is below 0.05.

## Data

| Dataset | Used for | Source |
|---|---|---|
| CHIRPS v2.0 daily rainfall (0.05°) | Onset-of-rains dates | Climate Hazards Center, UC Santa Barbara: https://www.chc.ucsb.edu/data/chirps (Funk et al., 2015, *Scientific Data* 2:150066) |
| GADM 4.1 Malawi, level 2 | District boundaries | https://gadm.org, downloaded automatically by `02_extract_oor_dates.py` |

The raw CHIRPS NetCDF files (`data/raw/chirps/*.nc`) and the GADM file (`data/raw/*.geojson`) are large and are not in git.

## How to run

### Quick demo (synthetic data, Python only)

```bash
pip install -r requirements-lite.txt
python scripts/python/03_export_for_r.py --synthetic
streamlit run dashboard/app.py
```

The repo already includes trend tables in `outputs/tables/`, so the dashboard's trend tabs work straight away.

On Windows, `scripts/setup_windows_venv.ps1` creates a `.venv` and installs the same light packages (add `-Full` to install everything in `requirements.txt`):

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\setup_windows_venv.ps1
```

### Full pipeline (real CHIRPS data)

1. Set up Python (conda is easier for the geospatial packages):

   ```bash
   conda env create -f environment.yml
   conda activate crop-calendar
   ```

   Or run `pip install -r requirements.txt`.

2. Download the rainfall data and build the onset dataset. **Note:** the download URL in `01_download_chirps.py` (`.../CHIRPS-2.0/africa_daily/tifs/p05/chirps-v2.0.YYYY.days_p05.nc`) returned 404 Not Found when checked in December 2026, so this step fails until the URL is fixed:

   ```bash
   python scripts/python/01_download_chirps.py                 # 1990-2024; or e.g. --years 2010 2020
   python scripts/python/02_extract_oor_dates.py
   python scripts/python/03_export_for_r.py
   ```

3. Install the R packages and run the analysis:

   ```bash
   Rscript scripts/r/04_trend_analysis.R
   Rscript scripts/r/05_visualisations.R
   ```

   The R scripts need `tidyverse`, `trend`, `Kendall`, `broom`, `sf`, `patchwork`, `scales` and `ggrepel`. The report also needs `knitr` and `kableExtra`. `scripts/install_r_packages.ps1` installs some of these on Windows, but not `patchwork`, `ggrepel`, `knitr` or `kableExtra`.

4. View the results:

   ```bash
   streamlit run dashboard/app.py
   quarto render report/report.qmd --to html      # or --to pdf
   ```

### With make

The `Makefile` wraps the same steps: `make all` (setup, download, extract, export, analyse, plot), `make demo` (synthetic data, then the R analysis and figures, then the dashboard; needs R), `make dashboard`, `make report`, `make report-pdf` and `make clean`.

## Project structure

```
scripts/python/   01 download CHIRPS, 02 extract onset dates, 03 export for R
scripts/r/        04 trend analysis, 05 figures
scripts/*.ps1     Windows helpers: venv setup, R package install, R trend run
dashboard/app.py  Streamlit dashboard
report/           Quarto report and references.bib
data/processed/   oor_for_r.csv and metadata.json (currently synthetic)
outputs/tables/   district_trends.csv, regional_summary.csv, decade_means.csv
outputs/figures/  created by 05_visualisations.R (not committed)
```

## Known limitations

- The dashboard's "District map" tab matches district names against country names. It does not draw a real district map; for that, use `fig2_shift_map.png` from the R script (this needs the GADM file in `data/raw/`).
- `02_extract_oor_dates.py` takes a simple mean of the grid cells inside each area (the report text says area-weighted, but the code does not weight).
- The region labels in `03_export_for_r.py` are keyed on the 28 district names, while real output from `02_extract_oor_dates.py` uses GADM level 2 names, so most real rows would get region "Unknown". The other way round, the shift map in `05_visualisations.R` joins on GADM level 2 names, so the synthetic district names do not match it.

## Author

[George Sichinga](https://georgesichinga.github.io)

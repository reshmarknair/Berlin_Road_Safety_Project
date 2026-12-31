# Berlin Road Safety for Pedestrians and Cyclists

**Where should Berlin act first?**
A data science project for the Urban Technology seminar at BHT Berlin (winter semester 2026/27).

## Research question

Pedestrians and cyclists are Berlin's most vulnerable road users. Where are they most at risk, who lives on the most dangerous streets, and where should the city act first?

## Project status

- [x] Project folder set up
- [x] Raw data downloaded (all must-have datasets)
- [x] Data cleaned
- [ ] Analysis
- [ ] Map app
- [ ] Final presentation

## Data sources

All raw data is saved in `data/raw/` and is **not uploaded to GitHub** (see `.gitignore`).
To run this project, download the files from the links below and save them in the folders shown.

### Main datasets

| Dataset | File(s) in this project | Folder | Source (link) | Publisher | Years | Downloaded on |
|---|---|---|---|---|---|---|
| Accident locations (Unfallatlas) | `Unfallorte2021_EPSG25832_CSV` to `Unfallorte2025_EPSG25832_CSV` | `data/raw/Accident/` | https://unfallatlas.statistikportal.de (menu: Opendata) | Statistische Ämter des Bundes und der Länder | 2021–2025 | 09.12.2026 |
| Police road safety reports ("Verkehrssicherheitslage in Berlin") | `verkehrssicherheitslage_2021...` to `..._2025` (PDF) | `data/raw/Police_reports/` | https://www.berlin.de/polizei/aufgaben/verkehrssicherheit/verkehrsunfallstatistik/ | Polizei Berlin | 2021–2025 | 09.12.2026 |
| LOR planning areas (542 Planungsräume) | `lor_2023.geo.json` | `data/raw/LOR/` | https://www.berlin.de/sen/stadt/stadtdaten/stadtwissen/sozialraumorientierte-planungsgrundlagen/lebensweltlich-orientierte-raeume/ | Senatsverwaltung für Stadtentwicklung, Bauen und Wohnen | Version 01/2023 | 09.12.2026 |
| Social monitoring (MSS 2025) | `mss2025_status.json` | `data/raw/mss/` | https://gdi.berlin.de/services/wfs/mss_2025?service=WFS&version=2.0.0&request=GetFeature&typeNames=mss_2025:mss2025_indizes_542&outputFormat=application/json | Senatsverwaltung für Stadtentwicklung, Bauen und Wohnen | 2025 edition (data 31.12.2022–31.12.2024) | 09.12.2026 |
| Population per planning area | included in `mss2025_status.json` (column `ew`) | `data/raw/mss/` | same as MSS | Senatsverwaltung für Stadtentwicklung, Bauen und Wohnen | 31.12.2024 | 09.12.2026 |
| Traffic volumes, cars (DTVw Kfz) | `car2023.json` | `data/raw/traffic/` | https://daten.berlin.de/datensaetze/verkehrsmengen-dtvw-2023-wfs-9fc4ea36 | Senatsverwaltung für Mobilität, Verkehr, Klimaschutz und Umwelt | 2023 | 09.12.2026 |
| Traffic volumes, bikes (DTVw 12h Rad) | `bike.json` | `data/raw/traffic/` | https://www.berlin.de/sen/uvk/verkehr/verkehrsmanagement/verkehrserhebungen/ | Senatsverwaltung für Mobilität, Verkehr, Klimaschutz und Umwelt | 2023 | 09.12.2026 |

### Bike infrastructure and inner city

| Dataset | File | Folder | Source (direct download link) | Publisher | License | Downloaded on |
|---|---|---|---|---|---|---|
| Bike lanes (Radverkehrsanlagen) | `radverkehrsanlagen.json` | `data/raw/bike_infra/` | https://gdi.berlin.de/services/wfs/radverkehrsanlagen?service=WFS&version=2.0.0&request=GetFeature&typeNames=radverkehrsanlagen:b_radverkehrsanlagen&outputFormat=application/json | Senatsverwaltung für Mobilität, Verkehr, Klimaschutz und Umwelt | Datenlizenz Deutschland – Zero 2.0 | 16.12.2026 |
| Bicycle streets (Fahrradstraßen) | `fahrradstrassen.json` | `data/raw/bike_infra/` | https://gdi.berlin.de/services/wfs/fahrradstrassen?service=WFS&version=2.0.0&request=GetFeature&typeNames=fahrradstrassen:fahrradstrassen&outputFormat=application/json | Senatsverwaltung für Stadtentwicklung, Bauen und Wohnen | Datenlizenz Deutschland – Zero 2.0 | 16.12.2026 |
| Inner city / S-Bahn ring (Umweltzone) | `umweltzone.json` | `data/raw/extra/` | https://gdi.berlin.de/services/wfs/umweltzone?service=WFS&version=2.0.0&request=GetFeature&typeNames=umweltzone:umweltzone&outputFormat=application/json | Senatsverwaltung für Mobilität, Verkehr, Klimaschutz und Umwelt | Datenlizenz Deutschland – Zero 2.0 | 16.12.2026 |

**Key columns in the MSS file:** `plr_id` (planning area ID, used to join datasets), `plr_name` (area name), `ew` (residents on 31.12.2024), `si_n` / `si_v` (social status index, number and label), `kom` (only areas marked `gültig` have a valid index).

**Key column in the bike traffic file:** `dtvw_rad` (bikes per average weekday on the street segment, counted over 12 hours).

**Licenses:** please check the license shown on each download page and name the publisher when using the data.

## Folder structure

```
Berlin_Road_Safety_Project/
├── data/
│   ├── raw/            # original downloads, never edited
│   └── processed/      # cleaned files, created by the notebooks
├── notebook/           # Jupyter notebooks, in order 00_ to 06_
├── app/                # Streamlit map app
├── visualisation/      # saved charts and maps
├── ppt/                # presentation
└── README.md
```

## How to run

1. Create the environment:
   ```
   conda create -n roadsafety -c conda-forge python=3.12 geopandas pandas matplotlib seaborn statsmodels esda libpysal folium streamlit jupyter notebook openpyxl
   conda activate roadsafety
   pip install streamlit-folium
   ```
2. Download the data (see tables above) into `data/raw/`.
3. Run the notebooks in `notebook/` in order.
4. Start the map app:
   ```
   streamlit run app/app.py
   ```

## Author

Reshma, M.Sc. Data Science, Berliner Hochschule für Technik (BHT)

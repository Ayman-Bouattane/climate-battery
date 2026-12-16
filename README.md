# Climate-Battery

A PostgreSQL/PostGIS data warehouse that puts Morocco's 2014 and 2024 censuses and its environmental data on one administrative geography. I designed and built it during a two-month internship (July–August 2026) at the Observatoire des Conditions de Vie de la Population, Haut-Commissariat au Plan (HCP).

**This page describes the work. The code and the database are sensitive and aren't published.**

| 1,628 | 45.5 million | 197 | 105 |
|:---:|:---:|:---:|:---:|
| administrative units | daily climate rows, 1950 to 2026 | documented entries in the data dictionary | automated quality checks |

## Architecture

![Architecture: six groups of sources, Python pipelines, a PostGIS database, quality checks and the tools that read it](images/architecture.png)

The warehouse covers the Kingdom, 12 regions, 75 provinces and 1,540 communes.

| Layer | Source | Content |
|---|---|---|
| Census | RGPH 2014 and 2024 | Population by area type and sex |
| Terrain | SRTM | 17 indicators |
| Climate | ERA5-Land | 76 years of daily data, 33 derived indicators |
| Air quality | ACAG, CAMS | Satellite PM2.5 and CAMS pollutants |
| Land cover | GLC-FCS30D, Esri/Impact Observatory | Two independent products |
| Vegetation | MODIS | Vegetation indices and a drought anomaly |

## What the data shows

### Morocco is warming

![Mean temperature, days above 35 °C and frost days per year, 1950 to 2025](images/warming.png)

Temperature rose by 0.23 °C per decade over 1950–2025 (95% interval 0.17 to 0.28). Days above 35 °C went from 48 a year in the 1950s to 71 in the 2020s, and frost days fell from 9.9 to 2.4.

*Area-weighted mean of the twelve regions, ERA5-Land. Far fewer observations constrain the years before 1979, so they are less certain.*

### Four drought years in a row

![Vegetation anomaly by year, 2012 to 2026](images/drought.png)

Vegetation stayed below normal every year from 2022 to 2025. The signal comes from satellite images alone, with no rainfall data.

*MODIS NDVI, as a z-score against the same fortnight of the reference period. "National row" is the whole country weighted by area, so the Sahara counts for more. 2026 covers January to August only.*

### Irrigation is not where the cropland is

![Irrigated share of cropland and cropland share of land, by region, 2022](images/irrigation.png)

Drâa-Tafilalet has only 2% cropland but the third-highest irrigated share: oasis farming exists because it is irrigated. Casablanca-Settat is the opposite, with 83% cropland and 8.8% of it irrigated. Either column alone would misread both regions.

Between 2000 and 2022, irrigated cropland grew by 11% nationally and built-up land by 28%.

*GLC-FCS30D land cover.*

### Dust explains most of the swings in air quality

![PM2.5 split into dust and non-dust, and NO2, 2003 to 2025](images/air-quality.png)

Splitting PM2.5 into its two parts separates Saharan dust, which changes from year to year, from the rest, which has risen slowly since 2003.

*CAMS model values, weighted by population. They weren't checked against Moroccan stations.*

### By province

![Extra days above 35 °C a year, 2016–2025 against 1961–1990, and SPEI-12 drought index in 2023, by province](images/map-climate.png)

Hot days increased most inland: Fquih Ben Salah and Khouribga gained more than 30 days above 35 °C a year, while Midelt and the Strait of Gibraltar coast gained about one. In 2023, 32 of the 75 provinces were in extreme drought (SPEI below −2), with the worst values in the Rif.

![Irrigated share of cropland in 2022, and population change between the 2014 and 2024 censuses, by province](images/map-land-people.png)

Irrigation is concentrated in the Gharb, the Tadla and the oases of the south-east. Between the censuses, 22 provinces lost people, Rabat among them (−11%), while Nouaceur and Médiouna, on the edge of Casablanca, doubled.

*75 provinces, ERA5-Land, GLC-FCS30D and RGPH 2014/2024. The maps are pictures only: the boundary files aren't published.*

## Problems I had to solve

**A wrong scale factor that raised no error.** An example in the data catalogue multiplies the PM2.5 values by 0.1. That would have made Morocco's air cleaner than Iceland's. The producer's documentation has no such factor, and a test on five cities from Reykjavik to Delhi confirmed it: the scaled values were about ten times too low everywhere.

**Six hours of extraction lost.** I re-ran a schema file that began by dropping the daily climate table. Since then, every reply is saved to disk before it reaches the database, and no script can drop that table.

**A drought index that wasn't standardised.** The mean of SPEI over its own baseline was 0.43 instead of 0. The textbook fitting formulas fail when the sample is skewed towards low values. With Hosking's form of the same distribution, the mean is 0.00 and the standard deviation 0.98.

**A roll-up with the wrong weights.** Province values computed from communes disagreed with a direct extraction. Pixels on a shared boundary were counted twice, by up to 16% in Rabat. Weighting by area fixed it.

**A storage design I reversed.** One row per indicator value would have taken about 400 MB for the annual climate indicators. One table per family takes about 35 MB and answers the same question in one row instead of 32.

## Data quality

The suite runs 105 checks in one to two minutes: 91 errors that must never happen and 14 warnings. In version 1.1 no error-level check fails. Three warnings remain, and all three come from the source data.

A check that has never failed proves nothing, so I injected known faults and looked at what the suite caught:

| Faults injected | Detected |
|---|---|
| 20 in geography and census | 20 |
| 14 in the later environmental layers | 9 |

The five missed faults show where the suite is still weak, for example when every table from one source is wrong by the same factor.

## Limitations

- The climate, air quality and vegetation layers weren't compared with ground measurements in Morocco.
- I wrote both the checks and the injected faults, so this is an internal test.
- The database can be restored from a backup, which is tested. Rebuilding everything from the sources has never been run from start to finish.

## Stack

Python 3.12, PostgreSQL 16, PostGIS 3.5, Docker, Google Earth Engine, Copernicus ADS, SciPy.

## Data credits

Charts contain modified Copernicus Climate Change Service and Copernicus Atmosphere Monitoring Service information (ERA5-Land, CAMS EAC4), GLC-FCS30D land cover (CC BY 4.0) and NASA MODIS MOD13Q1 data. Neither the European Commission nor ECMWF is responsible for any use of this information.

## Author

Ayman Bouattane

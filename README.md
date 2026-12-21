# Neighborhood Conditions Across NYC ZIP Codes

## About the project

New York City neighborhoods differ sharply in income, the problems residents report, how often emergency crews respond, and how safe the streets are. This project compares five ZIP-code-level indicators across the city to see where they overlap and whether the relationships between them are especially pronounced in the Bronx:

- Median household income
- 311 service requests
- Fire incidents
- Serious-injury vehicular crashes
- Emergency incidents handled by NYC Emergency Management (OEM)

The analysis covers 177 NYC ZIP-code areas (modified ZIP Code Tabulation Areas). Counts are shown on maps, converted to rates per 1,000 residents for comparison, and the relationships between indicators are measured with Spearman rank correlation, citywide, outside the Bronx, and for each borough.

The questions it asks:

1. Where is each indicator concentrated, and do the high-value areas overlap?
2. Is household income associated with 311, fire, crash, or OEM incident rates?
3. Do ZIP codes with more crashes, 311 requests, or fire incidents also have more of the others?
4. Are these relationships consistent across NYC, or different in the Bronx?

### Main findings

- 311 requests, fire incidents, and crashes are high in the same parts of the city: the western Bronx and central and eastern Brooklyn.
- Fire incident rates and OEM incident rates are strongly associated citywide (Spearman's rho = 0.68) and in every borough.
- Income is only weakly related to fire incident rates citywide (-0.15), but strongly in the Bronx (-0.69).

The analysis is exploratory. It shows geographic patterns at the ZIP-code level, not the causes of those patterns or anything about individual residents.

## Datasets

| Dataset | Source | Period | Link |
|---|---|---|---|
| 311 service requests | NYC 311 | 2022 | [NYC Open Data](https://data.cityofnewyork.us/Social-Services/311-Service-Requests-from-2020-to-Present/erm2-nwe9/about_data) |
| Fire incidents (incidents responded to by fire companies) | FDNY | 2022-2024 | [NYC Open Data](https://data.cityofnewyork.us/Public-Safety/Incidents-Responded-to-by-Fire-Companies/tm6d-hbzd/about_data) |
| Serious-injury vehicular crashes (SIRTA program) | NYC Department of Transportation | 2022-2024 | [NYC Open Data](https://data.cityofnewyork.us/Transportation/Serious-Injury-Response-Tracking-Analysis-Program-/xeqp-qz8h/about_data) |
| Emergency response incidents | NYC Emergency Management (OEM) | 2017-2022 | [NYC Open Data](https://data.cityofnewyork.us/Public-Safety/Emergency-Response-Incidents/pasr-j7fb/about_data) |
| Median household income (table B19013) and population (table B01003) | U.S. Census Bureau, American Community Survey 5-year estimates | 2016-2020 | [Census Bureau ACS](https://www.census.gov/programs-surveys/acs) |
| ZIP-code boundaries (MODZCTA) | NYC Department of Health | n/a | [NYC Open Data](https://data.cityofnewyork.us/Health/Modified-Zip-Code-Tabulation-Areas-MODZCTA-Map/5fzm-kpwv) |

Notes on the data:

- **Different periods:** the datasets cover different years (311 is a single year; OEM incidents span six), so the analysis compares geographic patterns, not events in the same period.
- **OEM incidents** are emergency responses by NYC Emergency Management. They are not a complete record of ambulance dispatches or all emergency-service activity.
- **Fire incident records** include all incidents fire companies responded to, such as medical responses and false alarms, not only fires.
- **Crashes and OEM incidents** have coordinates and were assigned to ZIP-code areas by spatial matching. 311 requests and fire incidents were assigned using their ZIP-code field.

## Disclaimer: data files not included

Some of the raw data files are **not included in this repository because of file-size constraints**. To reproduce the analysis, download each dataset from the links above and save the files in the project folder under the filenames referenced in the first code chunk of the report's `.qmd` file. For the same reason, only 2022 is used for the 311 data.

## Reproducing the report

1. Download the datasets listed above and place them in the project folder.
2. Open the report's `Final Report.qmd` file in RStudio (or any editor with Quarto installed).
3. Render it with Quarto to produce the PDF report.

The code uses R with the `tidyverse`, `sf`, `scales`, and `knitr` packages.

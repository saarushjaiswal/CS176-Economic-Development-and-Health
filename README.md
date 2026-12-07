# Economic Development and Health Outcomes Across Countries

Purdue University Indianapolis | CS 17600 | Fall 2026 | Team 1

Authors: Nabeel Barakat, Aarush Jaiswal, Tejas Burri, Khalid Alzahrani.

## Overview
The project uses Python, pandas and Matplotlib to study how GDP per capita relates to life expectancy and under-five mortality across countries. Three datasets were joined on country code and year, yielding 6,469 matching observations before missing-value filtering (6,299 afterward). The 2023 GDP/life-expectancy Pearson correlation was 0.75. This is observational analysis, not evidence of causation.

## Documents
- [Final report](documents/final-report.pdf)
- [Initial report](documents/initial-report.pdf)
- [Final presentation](documents/final-presentation.pptx)

## Original project links
- [Ed Workspace and notebook](https://edstem.org/us/courses/102545/workspaces/pHOWBYmfecTgAJNmMc0JQmZfPBb79beH)
- [Google Slides presentation](https://docs.google.com/presentation/d/18A3VO6n_vp8HD5I2KrK-3CUMWY4X-d_x87vX8dQy1qk/edit)
- [Original presentation](https://docs.google.com/presentation/d/11KjI-f2P185sDT2wrOWPd72PpHogEnIT/edit)

## Data sources
| Dataset | Original file | Rows |
|---|---|---:|
| [GDP per capita](https://ourworldindata.org/grapher/gdp-per-capita-worldbank) | gdp-per-capita-worldbank.csv | 7,445 |
| [Life expectancy](https://ourworldindata.org/grapher/life-expectancy) | life-expectancy.csv | 21,565 |
| [Child mortality](https://ourworldindata.org/grapher/child-mortality) | child-mortality.csv | 17,066 |

Source: Our World in Data. The exact original CSVs and notebook are in the Ed workspace download; that ZIP has been downloaded but is pending upload to this repository. Live source data may change over time.

## Visualizations
Regional scatter plot, country-level time series, GDP-quartile mortality bar chart, stacked life-expectancy histogram, and mortality-quartile life-expectancy box plot.

## Reproduction
Extract the workspace ZIP, install pandas, matplotlib and Jupyter, and open CS176_Final_Project.ipynb with the three CSVs alongside it.

Private archive of team coursework; no redistribution license is asserted.

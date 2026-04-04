# World Data Analysis in R

An exploratory data analysis project using the **World Values Survey** and **Web Analytics** datasets, written in R with the tidyverse ecosystem.

---

## Overview

This project demonstrates core R programming skills — data wrangling, aggregation, joins, and visualization — applied to two real-world datasets. The analysis is divided into two parts:

- **Part 1 — World Values Survey:** Join, filter, and summarize cross-national survey data to explore demographics and attitudes across countries.
- **Part 2 — Web Analytics:** Visualize website engagement metrics using both base R graphics and ggplot2.

---

## Datasets

| File | Description |
|------|-------------|
| `WorldValues3.csv` | World Values Survey microdata with respondent-level fields: country code, survey year, birth year, life satisfaction, income, education, immigrant status, marital status, and life expectancy. |
| `CountryCodes3.csv` | Lookup table mapping numeric country codes to country names. |
| `WebAnalytics3.csv` | Web analytics records by city/country/region with page views, time on page, downloads, unique visitors, visits, conversion rate, and traffic source. |

---

## Analysis

### Part 1 — World Values Survey

1. **Data Loading & Join** — Load survey and country code data, then join on country code to resolve readable country names.
2. **Variable Selection** — Drop redundant demographic columns (`Income`, `Education`, `lifeexpect`) and inspect the resulting dimensions.
3. **Age & Immigration Summary** — Derive respondent age from birth year and survey year, then compute average age and immigrant share by country. Surface the top 5 oldest-skewing countries.
4. **Marital Status & Immigration (China)** — Group by country and marital status to calculate the immigrant percentage within each marital category, filtered to China.
5. **Life Satisfaction Function** — Define a reusable `meanSat()` function that returns average life satisfaction for any given country.

### Part 2 — Web Analytics

6. **Base R Scatter Plot** — Plot `TimeOnPage` vs. `PageViews` using base R graphics with custom point style, axis labels, and x-axis limits.
7. **ggplot2 Scatter Plot** — Recreate the same scatter plot using ggplot2 for a direct comparison of the two plotting systems.
8. **Downloads vs. Conversion Rate** — Visualize `TotalDownloads` (as a factor) against `ConversionRate` with and without jitter to reveal overplotting.
9. **Regional Conversion Rate Boxplots** — Compare conversion rates across regions using a styled boxplot, then extend it with `facet_wrap` by traffic source and source-colored fills.

---

## Technologies

- **Language:** R
- **Packages:** `tidyverse` (dplyr, ggplot2, tidyr), base R graphics

---

## Files

```
world_data_analysis.R   # Main analysis script
WorldValues3.csv        # World Values Survey data
CountryCodes3.csv       # Country code lookup table
WebAnalytics3.csv       # Web analytics data
```

---

## Running the Analysis

Open `world_data_analysis.R` in RStudio (or any R environment) and run the script. The working directory should be set to the project root so the CSV files are found by the relative paths in the script.

```r
setwd("path/to/worlddata")
source("world_data_analysis.R")
```

---

README written with the assistance of [Claude Code](https://claude.ai/code) by Anthropic.

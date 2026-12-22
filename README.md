# What Drives Building Energy Use Beyond Square Footage?

My analysis is motivated by finding ways to improve energy estimations using easy to find data points for large scale estimations. Square footage is the most common way to estimate how much energy a building uses. In this project I test how well SQFT predicts energy use on its own, and how much a multi-linear model improves when I add other data points that are easy to find, like building type, region, year built and main heating fuel.

I did the analysis twice: once for U.S. homes and once for U.S. commercial buildings.

**Read the reports:**

- **[Homes (RECS)](https://elliewilser.github.io/Portfolio-Data-Science/projects/household-energy-report.html)**
- **[Commercial buildings (CBECS)](https://elliewilser.github.io/Portfolio-Data-Science/projects/commercial-energy-report.html)**

## Data

Both datasets come from the U.S. Energy Information Administration (EIA). Each report loads the public use file straight from the EIA website, so there is nothing to download first.

- The [2020 Residential Energy Consumption Survey (RECS)](https://www.eia.gov/consumption/residential/data/2020/) covers 18,496 U.S. households.
- The [2018 Commercial Buildings Energy Consumption Survey (CBECS)](https://www.eia.gov/consumption/commercial/data/2018/index.php?view=microdata) covers 6,436 U.S. commercial buildings. It is the latest CBECS with public energy data.

| Data point | RECS (homes) | CBECS (commercial buildings) |
|----|----|----|
| Energy use (response) | TOTALBTU | MFBTU |
| Square footage | SQFTEST | SQFT |
| Type | TYPEHUQ (housing type) | PBA (building type) |
| Census region | REGIONC | REGION |
| Year built | YEARMADERANGE | YRCONC |
| Main heating fuel | FUELHEAT | HT1 and the yes/no question for each fuel (NGHT1, ELHT1, ...) |
| Survey weight | NWEIGHT | FINALWT |
| Replicate weights | NWEIGHT1-NWEIGHT60 | FINALWT1-FINALWT151 |

For CBECS I used the main heating fuel, not the type of heating equipment, since the fuel is much easier to find at a large scale.

## Methods

- Converted missing value codes to NA, and kept homes and buildings with no heating as their own category
- Log transformed BTUs and SQFT, since both are right skewed
- Fit five weighted linear models using the survey weights, adding predictors one step at a time
- Compared models with adjusted R² and RSS
- Used the EIA replicate weights with the R `survey` package for standard errors, p-values and Wald tests that account for the survey design
- Checked linearity, normality and constant variance with residual plots

## Results

| Model | Homes (RECS) adjusted R² | Commercial (CBECS) adjusted R² |
|----|----|----|
| log(SQFT) | 0.339 | 0.536 |
| \+ Type + Region | 0.509 | 0.699 |
| \+ Year built | 0.522 | 0.700 |
| \+ Heating fuel | 0.624 | 0.751 |
| \+ Year built + Heating fuel (full model) | 0.629 | 0.752 |

**Homes**

- The full model reduces the RSS by about 44% compared to SQFT alone.
- Main heating fuel is the biggest single addition. Electric heated homes use about 39% fewer BTUs than similar homes heated with natural gas.
- Apartments in 5+ unit buildings use about 39% less energy than detached single-family homes of the same size.
- Homes built in 2016-2020 use about 22% less energy than homes built before 1950.

**Commercial buildings**

- The full model reduces the RSS by about 47% compared to SQFT alone.
- Building type is the biggest single addition. Restaurants and grocery stores use about four times as much energy as offices of the same size, and warehouses about 53% less.
- Electric heated buildings use about 35% fewer BTUs than similar buildings heated with natural gas.
- Year built and region are not significant once building type and heating fuel are known.

SQFT alone misses a lot of the variation in energy use. A few easy to find data points, especially building type and heating fuel, give a much better estimate for large scale estimations.

## Running the Reports

The reports are [Quarto](https://quarto.org/) documents written in R. To render them, install R with the `dplyr`, `ggplot2` and `survey` packages, then run:

```bash
quarto render final_project_606.qmd
```

```bash
quarto render cbecs_commercial_energy.qmd
```

## Files

- `final_project_606.qmd` / `.html`: the homes (RECS) report
- `cbecs_commercial_energy.qmd` / `.html`: the commercial buildings (CBECS) report
- `final_project_606_presentation.qmd` / `.html`: slides from the original class presentation, which uses an earlier version of the RECS model

## References

Diez, D., Çetinkaya-Rundel, M., & Barr, C. D. (2019). *OpenIntro statistics* (4th ed.). OpenIntro.

U.S. Energy Information Administration. (2023). *2020 Residential Energy Consumption Survey (RECS) public use microdata file* (Version 7).

U.S. Energy Information Administration. (2022). *2018 Commercial Buildings Energy Consumption Survey (CBECS) public use microdata file*.

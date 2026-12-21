# What Drives Household BTUs Beyond Square Footage?

Square footage is the most common way to estimate how much energy a home uses. In this project I test how well SQFT predicts household energy use on its own, and how much a multi-linear model improves when I add housing type, census region, year built and main heating fuel.

**[View the full report](final_project_606.html)** (download the HTML file and open it in a browser)

## Data

I used the U.S. Energy Information Administration's [2020 Residential Energy Consumption Survey (RECS)](https://www.eia.gov/consumption/residential/data/2020/), which covers 18,496 U.S. households. The report loads the public use file straight from the EIA website, so there is nothing to download first.

| Variable | Description |
|----|----|
| TOTALBTU | Total annual energy use in thousand BTU (response) |
| SQFTEST | Square footage of the home |
| TYPEHUQ | Housing type (mobile home, single-family detached or attached, apartment) |
| REGIONC | Census region |
| YEARMADERANGE | Year range the home was built |
| FUELHEAT | Main space heating fuel |
| NWEIGHT | Survey weight |

## Methods

- Converted RECS missing value codes to NA, and kept homes with no heating as their own category
- Log transformed BTUs and SQFT, since both are right skewed
- Fit five weighted linear models using the RECS sampling weights, adding predictors one step at a time
- Compared models with adjusted R², RSS and ANOVA
- Checked linearity, normality, constant variance and independence with residual plots

## Results

| Model | Adjusted R² |
|----|----|
| log(SQFT) | 0.340 |
| \+ Housing type + Region | 0.509 |
| \+ Year built | 0.522 |
| \+ Heating fuel | 0.624 |
| \+ Year built + Heating fuel (full model) | 0.629 |

- The full model reduces the RSS by about 44% compared to SQFT alone.
- Main heating fuel is the biggest single addition. Electric heated homes use about 39% fewer BTUs than similar homes heated with natural gas.
- Apartments in 5+ unit buildings use about 39% less energy than detached single-family homes of the same size.
- Homes built in 2016-2020 use about 22% less energy than homes built before 1950.

SQFT alone misses a lot of the variation in household energy use. Knowing how a home is heated, what type of home it is, and when it was built gives a much better estimate.

## Running the Report

The report is a [Quarto](https://quarto.org/) document written in R. To render it, install R with the `dplyr` and `ggplot2` packages, then run:

```bash
quarto render final_project_606.qmd
```

## Files

- `final_project_606.qmd`: the report source
- `final_project_606.html`: the rendered report
- `final_project_606_presentation.qmd` / `.html`: slides from the original class presentation, which uses an earlier version of the model

## References

Diez, D., Çetinkaya-Rundel, M., & Barr, C. D. (2019). *OpenIntro statistics* (4th ed.). OpenIntro.

U.S. Energy Information Administration. (2023). *2020 Residential Energy Consumption Survey (RECS) public use microdata file* (Version 7).

# Virginia HD-THC Retailer Analysis

An independent spatial analysis of Virginia's hemp-derived THC (HD-THC) retail landscape, examining the relationships between retailer distribution, neighborhood characteristics, public health, and commercial activity.

## Project Website

**[View the full analysis](https://mofarley.github.io/va-hdthc-analysis/)**

Project website includes:

- Research findings and regulatory context
- An interactive Tableau dashboard exploring retailer distribution and data sources
- An interactive geospatial map of estimated spatial effects
- A technical appendix documenting statistical methods, model diagnostics, and sensitivity analyses

## Analysis Overview

This project integrates retailer locations from multiple identification sources with census tract-level demographic, public health, and commercial data. Bayesian spatial count models are used to investigate associations between neighborhood characteristics and retailer distribution while accounting for residual spatial variation.

## Analysis Code

The following notebooks document the primary data preprocessing and statistical modeling workflows.

| Notebook | Language | Description |
|---|---|---|
| [preprocessing.ipynb](notebooks/preprocessing.ipynb) | Python | Data collection, cleaning, source integration, geospatial processing, and preparation of the analytical dataset. |
| [modeling.rmd](notebooks/modeling.rmd) | R | Count regression, Bayesian spatial modeling using R-INLA, model evaluation, and posterior analysis. |

### Reproducibility

The notebooks are provided as technical work samples documenting the analytical workflow. They are not currently configured for end-to-end reproduction and may require additional datasets, dependencies, and adjustments to local file paths.

## Tools & Technologies

- **Python:** Pandas, GeoPandas, NumPy, Matplotlib, Folium
- **R:** R-INLA, tidyverse, sf
- **Statistical methods:** Poisson regression, negative binomial regression, Bayesian hierarchical modeling, BYM2 spatial models
- **Data visualization:** Tableau, Folium
- **Publishing:** Quarto, GitHub Pages

## Data Sources

- Virginia Department of Agriculture and Consumer Services (VDACS)
- Google Maps API
- OpenStreetMap
- U.S. Census Bureau — American Community Survey
- CDC PLACES
- HUD-USPS Address Vacancy Data

Additional information regarding data collection, variable construction, and methodological limitations is available on the project website.

## Author

© 2026 Moses Farley. Text licensed under CC BY 4.0; source code licensed under MIT.

**This project was conducted independently and does not represent the official findings or views of any government agency.**
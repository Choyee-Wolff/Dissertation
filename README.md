# Cambridge house price prediction

MSc Data Science dissertation by Choyee Wolff.

## Research question
How can property characteristics and location help explain residential property prices in Cambridge?

## Approach
- Prepare property and geographical features, including floor area and distances to schools, stations, technology hubs and the city centre.
- Compare Ordinary Least Squares, Random Forest and XGBoost under random and spatial train-test splits.
- Interpret predictions using SHAP and explore local relationships using Geographically Weighted Regression (GWR).

## Findings
The accompanying [case study](https://github.com/Choyee-Wolff/choyee_cv/blob/main/P.cambridge.html) reports XGBoost log-price R² of 0.908 for the random split and 0.833 for the spatial split. These are not currency-scale accuracy measures. Spatial validation provides a different test of generalisation.

## Repository
- [Analysis notebook](House%20data.ipynb)
- CSV files containing geographical reference features.

## Reproducibility and limitations
The notebook uses local paths and references input files not included in this repository. A complete rerun requires the original inputs, updated paths and a compatible Python environment. GWR is exploratory; the model is not a production property valuation tool.

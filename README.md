# Spatially Explicit Aboveground Biomass Modeling

This project uses remote sensing and spatial data science to model aboveground biomass (AGB) in the Mangueirinha Indigenous Land, Brazil. It uses 2020 ESA Biomass CCI estimates as the target and Sentinel-1, Sentinel-2, SRTM elevation, and canopy-height products as predictors.

The [spatial modeling notebook](<notebooks/02 - Modelagem de Biomassa espacialmente explícita (2026).ipynb>) combines:

- Global and local Moran's I, LISA, and semivariograms to explore spatial patterns.
- Spatial blocks and cross-validation to compare a global Random Forest (RF) with a Geographical Random Forest (GRF).
- Feature selection, residual analysis, and a descriptive feature-space coverage diagnostic.
- GRF mapping and an exploratory comparison with Brazil's National Forest Inventory (IFN).

Against ESA, spatial cross-validation yielded RMSEs of **34.61 t/ha** for RF and **34.67 t/ha** for GRF. These measure agreement with a modeled product, not field accuracy. GRF is the primary mapping model because of the spatial focus, not demonstrated superiority.

You can read the full explanation for this project in this [medium article](https://medium.com/@sandrosena/por-que-a-geografia-pode-enganar-seus-modelos-de-machine-learning-5f1ebdddf9d0).

## Getting started

Create the environment and start Jupyter:

```bash
mamba env create -f environment.yml
mamba activate biomass-spatial-modeling
jupyter lab
```

Open the spatial notebook from `notebooks/`, authenticate Google Earth Engine, and set `EE_PROJECT` to your own project. Place the required study-area shapefile and input data in `input/`. Follow the notebook's instructions to export the sample CSV and predictor raster to Google Drive and download them locally; exports are disabled by default. GRF fitting and raster prediction can be slow. Maps and figures are saved to `output/`.

## Limitations

The IFN comparison is exploratory: collection dates and positional accuracy are unavailable, spatial supports differ, and shared reference sources cannot be ruled out.

## Related work

The [original notebook](<notebooks/01 - Modelagem de Biomassa (2024).ipynb>) and its [Medium article](https://medium.com/@sandrosena/modeling-above-ground-biomass-with-machine-learning-and-remote-sensing-e82a9ea9926f) present the earlier approach. This project also builds on work by [Giulia Molisse](https://github.com/giuliamolisse/AboveGroundBiomassEstimation) and [Erli Pinto dos Santos](https://github.com/eupassarinho/GoogleEarthEngine-sentinel1-vegetation-indices).

# Spatially Explicit Aboveground Biomass Modeling

This project uses remote sensing and spatial data science to model aboveground biomass (AGB) in the Mangueirinha Indigenous Land, Brazil. It uses 2020 ESA Biomass CCI estimates as the target and Sentinel-1, Sentinel-2, SRTM elevation, and canopy-height products as predictors.

The [spatial modeling notebook](<notebooks/02 - Modelagem de Biomassa espacialmente explícita (2026).ipynb>) combines:

- Global and local Moran's I, LISA, and semivariograms to explore spatial patterns.
- Spatial blocks and cross-validation to compare a global Random Forest (RF) with a Geographical Random Forest (GRF).
- Feature selection, residual analysis, and a descriptive feature-space coverage diagnostic.
- GRF mapping and an exploratory comparison with Brazil's National Forest Inventory (IFN).

GRF is the primary mapping model because of the spatial focus, not demonstrated superiority. Results from the earlier sampling workflow do not describe the new native-grid workflow, which requires a fresh run.

You can read the full explanation for this project in this [medium article](https://medium.com/@sandrosena/por-que-a-geografia-pode-enganar-seus-modelos-de-machine-learning-5f1ebdddf9d0).

## Getting started

Create the environment and start Jupyter:

```bash
mamba env create -f environment.yml
mamba activate biomass-spatial-modeling
jupyter lab
```

Open the spatial notebook from `notebooks/`, authenticate Google Earth Engine, and set `EE_PROJECT` to your own project. Place the required study-area shapefile and input data in `input/`. Follow the notebook to export six band groups on the native ESA grid to Google Drive (exports are disabled by default), download them to `input/esa_native_2020_groups/`, and assemble the stack and samples locally. If a GeoTIFF lacks band descriptions, the notebook requires explicit confirmation of its task and band order. The three-pixel systematic stride is not exactly 300 m in both directions. GRF fitting and raster prediction can be slow. New maps and figures are saved to `output/esa_native/`.

## Limitations

Agreement with ESA is not field accuracy; ESA and some predictors share input sources. Reprojection uses nearest-neighbor sampling, not spatial aggregation, and does not make the sources' physical footprints equivalent. The IFN comparison is exploratory: collection dates and positional accuracy are unavailable, spatial supports differ, and shared reference sources cannot be ruled out.

## Related work

The [original notebook](<notebooks/01 - Modelagem de Biomassa (2024).ipynb>) and its [Medium article](https://medium.com/@sandrosena/modeling-above-ground-biomass-with-machine-learning-and-remote-sensing-e82a9ea9926f) present the earlier approach. This project also builds on work by [Giulia Molisse](https://github.com/giuliamolisse/AboveGroundBiomassEstimation) and [Erli Pinto dos Santos](https://github.com/eupassarinho/GoogleEarthEngine-sentinel1-vegetation-indices).

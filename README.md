# Corn Yield Predictor

**CSU Hackathon 2026 · USDA NASS Challenge · Team 15 (Prompt 2)**

Team: Haoye Chen, Keilani Kwan, Mateo Estrada, Robert O'Neil. Submitted April 25, 2026.

## Problem

Fewer farmers are returning USDA crop surveys, which makes survey-based corn yield estimates harder to produce. The challenge was to forecast state-level corn yield (bushels per acre) from satellite imagery and weather data instead.

## Approach

`corn_yield_pipeline.ipynb` ran in AWS SageMaker Studio with data stored in S3. It does the following:

1. **Satellite imagery.** Downloads NASA HLS Sentinel-2 (HLSS30) tiles with `earthaccess` for Iowa, Colorado, Wisconsin, Missouri and Nebraska, at three points in the 2025 season (around Aug 1, Sep 1 and Oct 1).
2. **Corn-only masking.** Loads each state's USDA Cropland Data Layer (CDL) raster, keeps the corn class, and reprojects the mask onto every HLS tile's grid.
3. **Cloud filtering.** Uses each tile's Fmask band to drop cloudy pixels.
4. **Vegetation index.** Computes NDVI and EVI from the red, near-infrared and blue bands, then averages them over clear corn pixels only to get one signal per state and date.
5. **Forecast.** Trains a ridge regression on 2005–2024 NASS QuickStats yields (year and state as features), then scales each state's 2025 baseline by its NDVI relative to a 0.65 benchmark.
6. **Uncertainty.** Puts a band around each forecast. The team's presentation also evaluates a weather-based cone of uncertainty built from NASA Daymet data and similar past years.

## Results

The team's submitted 2025 forecasts are in `yield_forecasts_2025.csv`. The presentation reports the following on held-out years:

- The cone of uncertainty contained every actual outcome in a typical year (2023), but only 70% in the 2022 drought. Methods based on similar past years struggle when a year has no good historical match.
- The mean absolute error was 17.6 bu/acre, compared with 4.3 for USDA's own forecasts.
- Forecasts ran consistently low. Colorado was the closest, 1.06 bu/acre high.

## Limitations

This is a hackathon prototype:

- The ridge model uses only year and state, so its cross-validation score in the notebook is poor (R² below zero). The NDVI scaling does most of the real work.
- The NDVI benchmark of 0.65 is a fixed assumption, not a fitted value.
- The submitted CSV and the forecasts printed in the saved notebook come from different runs, so their numbers differ.
- The S3 bucket the notebook reads from no longer exists. To re-run it you need a NASA Earthdata account, plus your own copies of the CDL rasters and NASS yield CSVs.

## Contributions

- **Robert O'Neil:** built the SageMaker notebook (imagery download, CDL masking, cloud filtering, NDVI aggregation and the forecasting model).
- **Haoye Chen:** [role]
- **Keilani Kwan:** [role]
- **Mateo Estrada:** [role]

## Provenance and credits

- Recovered from the hackathon's shared submission repository, [USDA-OCIO-EDMC/CSUHackathon2026](https://github.com/USDA-OCIO-EDMC/CSUHackathon2026), at commit `af80e61`. The files were removed from that repository later the same day.
- The original repository is MIT-licensed (Copyright (c) 2026 USDA OCIO EDMC). That license is kept in `LICENSE`.
- The second half of the notebook (Prithvi-EO multi-temporal crop classification) comes from IBM's [TerraTorch](https://github.com/IBM/terratorch) example notebook, which is Apache-2.0 licensed. Those cells were kept for reference and were not used for the forecasts.

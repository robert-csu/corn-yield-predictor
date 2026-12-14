# Corn Yield Predictor

A CSU Hackathon 2026 prototype that estimates 2025 state-level corn yields using satellite imagery and historical USDA yield data.

**Challenge:** USDA NASS Challenge · Team 15 · Prompt 2  
**Submitted:** April 25, 2026

## Overview

The challenge was to forecast corn yield, measured in bushels per acre, using satellite imagery and weather data as fewer farmers returned USDA crop surveys.

This notebook explores a satellite-based approach: identify corn-growing areas, filter cloudy imagery, calculate vegetation indices, and use those signals to adjust historical yield baselines.

## How it works

The notebook's main pipeline:

1. Downloads NASA HLS Sentinel-2 (HLSS30) imagery for Iowa, Colorado, Wisconsin, Missouri, and Nebraska, at three points in the 2025 growing season.
2. Uses each state's USDA Cropland Data Layer (CDL) raster to select corn pixels and align the mask with the satellite imagery.
3. Filters cloudy pixels using the HLS Fmask band.
4. Calculates NDVI and EVI, then averages the indices over clear corn pixels for each state and date.
5. Trains a ridge regression on 2005–2024 NASS QuickStats yields, using year and state as features. The 2025 baseline estimates are adjusted using each state's NDVI relative to a fixed 0.65 benchmark.
6. Produces forecasts and uncertainty estimates. The hackathon presentation also discusses a weather-based uncertainty cone using NASA Daymet data and analogous historical years.

## Results

The submitted forecasts are available in [`yield_forecasts_2025.csv`](yield_forecasts_2025.csv). The presentation reports:

- Mean absolute error of 17.6 bushels per acre, compared with 4.3 for USDA's forecasts.
- The uncertainty cone contained every actual outcome in the typical 2023 season, but 70% in the 2022 drought.
- Forecasts tended to be low; Colorado was the closest, at 1.06 bushels per acre above the actual yield.

See the [Team 15 presentation](Team15_Presentation.pdf) for additional results and context.

## Running the notebook

The notebook was developed in AWS SageMaker Studio and reads data from S3. The original S3 bucket is no longer available, so the notebook cannot be rerun from this repository as-is.

To reproduce the workflow, you will need:

- An AWS SageMaker environment.
- A NASA Earthdata account for accessing HLS imagery.
- Your own copies of the required state CDL rasters and NASS yield data.
- The dependencies used by the notebook.

The repository does not include a dependency lockfile or a complete, self-contained dataset. The notebook's saved outputs and the submitted CSV are provided as artifacts, but may not be reproducible without restoring the missing inputs and environment.

## Limitations

This is a hackathon prototype, not a validated operational forecasting system.

- The ridge model uses only year and state; its notebook cross-validation R² is below zero.
- The fixed NDVI benchmark of 0.65 is an assumption, not a fitted parameter.
- The submitted CSV and forecasts displayed in the saved notebook came from different runs, so their values do not match exactly.
- Historical analogues may not capture unusual conditions, such as a severe drought.

## Repository contents

- [`corn_yield_pipeline.ipynb`](corn_yield_pipeline.ipynb) — satellite imagery processing and forecasting notebook.
- [`yield_forecasts_2025.csv`](yield_forecasts_2025.csv) — submitted 2025 forecasts.
- [`Team15_Presentation.pdf`](Team15_Presentation.pdf) — hackathon presentation.
- [`LICENSE`](LICENSE) — MIT license and attribution details.

## Team

Team 15: Haoye Chen, Keilani Kwan, Mateo Estrada, and Robert O'Neil.

## Provenance and credits

The project files were recovered from the CSU team's submission in the [USDA-OCIO-EDMC/CSUHackathon2026](https://github.com/USDA-OCIO-EDMC/CSUHackathon2026) repository at commit [`af80e61`](https://github.com/USDA-OCIO-EDMC/CSUHackathon2026/commit/af80e61). The files were later removed from that repository.

The original repository is MIT-licensed; see [`LICENSE`](LICENSE). The notebook's second half includes an IBM TerraTorch multi-temporal crop-classification example. Those cells are retained for reference and were not used to produce the forecasts; the example is Apache-2.0 licensed.

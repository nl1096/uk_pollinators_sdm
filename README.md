# UK Pollinators SDM Project

This project models the combined impacts of climate and land-use change on the future distributions of UK pollinator species using Species Distribution Models (SDMs) in R.

## Folder structure
- `data_raw/` — unprocessed downloaded data (GBIF, WorldClim, etc.)
- `data_processed/` — cleaned or derived datasets
- `rasters/` — environmental raster layers
- `models/` — fitted SDMs and outputs
- `figs/` — maps and figures
- `scripts/` — analysis scripts
- `docs/` — notes, citations, write-ups

## Workflow
1. `scripts/01_download.R` — download occurrence and environmental data  
2. `scripts/02_clean_occurrences.R` — clean and thin occurrence data  
3. `scripts/03_env_process.R` — prepare and align environmental layers  
4. `scripts/04_modelling.R` — fit SDMs and evaluate performance  

All code is written for R 4.x and managed with **renv** for reproducibility.

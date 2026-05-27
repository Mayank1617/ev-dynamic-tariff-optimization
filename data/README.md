# Data

The raw datasets are **not committed** to this repository (they are provided in
the OpenProject Drive and are large). Download them and place the files directly
in this `data/` folder before running the notebook.

## Datasets

### 1. ACN-Data (Adaptive Charging Network)
- Source: https://ev.caltech.edu/dataset.html
- Coverage: 30,000+ EV charging sessions (Caltech & JPL workplace sites)
- Original format: JSON (converted to Excel for this project)

### 2. UrbanEV / ST-EVCDP (Shenzhen)
- Source: https://github.com/IntelligentSystemsLab/ST-EVCDP
- Coverage: large-scale urban charging, 5-minute interval data
- Format: CSV (wide format — one column per station)

## Expected files

The notebook reads the following files from this folder:

| File | Dataset | Used by notebook |
|------|---------|------------------|
| `acndata_sessions.json.xlsx` | ACN-Data | ✅ Phase 1 |
| `time.csv` | UrbanEV | ✅ Phase 1 (time index) |
| `occupancy.csv` | UrbanEV | ✅ Phase 1 |
| `volume.csv` | UrbanEV | ✅ Phase 1 |
| `duration.csv` | UrbanEV | ✅ Phase 1 |
| `price.csv` | UrbanEV | ✅ Phase 1 |
| `information.csv` | UrbanEV | ✅ Phase 1 (station metadata) |
| `adj.csv`, `distance.csv`, `stations.csv` | UrbanEV | Provided for reference (not required) |

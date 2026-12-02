# Data catalog | 数据清单

All entries below are candidates, not downloaded or validated. Confirm versions, coverage, access conditions and redistribution terms before use.

| Candidate | Portal | Intended use |
|---|---|---|
| Beck et al. 2023 | https://www.gloh2o.org/koppen/ ; https://doi.org/10.1038/s41597-023-02549-6 | Reference classes, monthly climatologies and agreement where available |
| CRU TS | https://crudata.uea.ac.uk/cru/data/hrg/ | Historical monthly temperature/precipitation |
| GPCC | https://www.dwd.de/EN/ourservices/gpcc/gpcc.html | Historical precipitation comparison |
| WorldClim | https://www.worldclim.org/ | Fine baseline climatology |
| CHELSA | https://chelsa-climate.org/ | Alternative fine baseline climatology |
| CMIP6 | https://esgf-node.llnl.gov/ | Historical and SSP tas/pr; optional daily/circulation variables |
| ERA5 | https://cds.climate.copernicus.eu/ | Regional circulation and precipitation diagnostics |
| Boundary and DEM | TBD | Mask, area statistics and contextual geography |

## Required record per dataset
Dataset/product ID; version; DOI and source; access date; license and redistribution permission; temporal coverage; resolution/grid/CRS; calendar; variables and units; model/member/experiment/grid label; file list/checksum; download command; local relative path; preprocessing history; missing-value rules; validation status.

## Storage
data/raw is immutable; data/interim is temporary; data/processed stores derived data; data/reference holds published comparison products. Keep large assets outside Git. Publish only licensed derived products and manifests. Record precise versions before running analysis.

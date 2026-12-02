# China Climate Atlas | 中国气候图集

Historical Evolution and Future Projections of Climate Zones in China (1901–2099)

**Status: planning / initialization. No scientific results yet.**

## Overview | 项目简介
An undergraduate research project exploring the spatial distribution and variability of climate across China using observational and climate model datasets. It combines independent Köppen–Geiger classification, regional CMIP6 model evaluation, Jiangnan Meiyu research and an interactive climate atlas.

本项目研究中国1901—2099年气候区划演变，比较 Beck 全球模式筛选与中国区域筛选，并开展独立的江南梅雨专题。科研与网站开发各占约一半投入，目标周期12周。

## Research objectives | 科研目标
- Reconstruct historical climate zones and validate against published maps.
- Project future zones under SSP1-2.6, SSP2-4.5 and SSP5-8.5, subject to availability.
- Compare unscreened, Beck-screened and China-region-screened ensembles using independent historical validation.
- Quantify area changes, transition hotspots, model agreement and temperature/precipitation sensitivity.
- Validate on coarse grids first, then produce finer maps using defensible data and downscaling.
- Investigate historical and future Jiangnan Meiyu-season precipitation, including areas whose climate class remains unchanged.

## Interactive atlas | 网站
Planned features: historical/future timeline; swipe comparison; grid-cell climate class and monthly temperature/precipitation charts; model and SSP selection; transition hotspots and model agreement; dedicated Meiyu Explorer.
Basic mode emphasizes accessibility; advanced mode exposes model selection, ensemble diagnostics, resolution, metadata and sensitivity experiments. React/TypeScript/Vite and MapLibre are candidate tools. No live website yet.

## Research documents
- [Research plan](docs/research_plan.md)
- [Meiyu research plan](docs/meiyu_research_plan.md)
- [Data catalog](docs/data_catalog.md)
- [Research log](docs/research_log.md)
- [Agent instructions](AGENTS.md)

## Planned structure
```text
docs/        plans, provenance, decisions
configs/     periods, grids, models and parameters
data/        local raw/interim/processed/reference data
src/         preprocessing, classification, evaluation, downscaling, analysis, meiyu
notebooks/   exploratory analysis
tests/       scientific and software validation
outputs/     generated research products
website/     interactive atlas
```
Directories will be created as implementation begins. Large data stay outside Git; record versions, licenses, checksums and retrieval instructions.

## Roadmap (targets, not completed)
- Weeks 1–2: literature, data audit, repository and environment.
- Weeks 2–4: classifier tests, historical maps, website prototype, Meiyu literature.
- Weeks 4–6: model evaluation and historical Meiyu analysis.
- Weeks 6–9: future classification, ensemble agreement, sensitivity and future Meiyu.
- Weeks 9–12: finer-grid feasibility, atlas integration, validation and report.

## Future work
Pre-1901/paleoclimate; China-specific monsoon classification; PCA/clustering; daily Meiyu onset/withdrawal, extremes and circulation mechanisms; larger ensembles; advanced downscaling. Monthly Meiyu research and its dedicated page are core deliverables.

## References
Beck et al. (2023), Scientific Data, https://doi.org/10.1038/s41597-023-02549-6
Data portal: https://www.gloh2o.org/koppen/

Code license and third-party redistribution permissions remain to be determined.

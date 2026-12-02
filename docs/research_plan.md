# Research Plan v1.0 | 中国气候图集

Status: approved direction; implementation and source verification pending.

## Scope
China, 1901–2099; modern reference 1991–2020. Historical windows: 1901–1930, 1931–1960, 1961–1990, 1991–2020. Candidate future windows: 2021–2050, 2041–2070, 2070–2099 (overlap intentional for now; confirm coverage and align reference comparisons). SSP1-2.6, SSP2-4.5, SSP5-8.5 subject to common availability. Twelve-week target; national classification is the main research line, Meiyu is a required regional case.

## Questions and experiments
| ID | Experiment | Acceptance criteria |
|---|---|---|
| EXP01 | Independent Köppen–Geiger classifier | Document exact rule version and threshold precedence; unit tests at boundaries, missing values and synthetic climates; compare like-for-like Beck inputs/maps where available. |
| EXP02 | Historical reconstruction | Monthly climatologies for each period; maps, area-weighted class proportions and transition matrices; document early data uncertainty. |
| EXP03 | CMIP6 screening | Common eligible pool, unscreened A, Beck-rule subset B, China-screened subset C; independent historical validation; reproducible scores and member counts. |
| EXP04 | Future projections | Monthly temperature and precipitation changes on common baseline; apply classification per model; report scenarios and assumptions. |
| EXP05 | Transitions and agreement | Changed-cell map, source/destination class, area statistics, change agreement and modal class agreement, valid counts and ties. |
| EXP06 | T/P sensitivity | Control, T-only, P-only, T+P using paired monthly climatologies; quantify transitions, not causal attribution. |
| EXP07 | Resolution sensitivity | Coarse workflow first; compare finer products with same inputs and area-weighted metrics; distinguish aggregate-before-classify from classify-before-aggregate. |
| EXP08 | Jiangnan Meiyu | Historical and future monthly seasonal precipitation analysis and dedicated website page; daily and circulation extensions conditional. |

## Model evaluation design
Pilot 5–10 candidate models, then expand if feasible. Record source_id, member_id, grid_label, experiment and version; avoid counting multiple members as independent models. Verify Beck screening rules and model list in original supplement before implementing. Evaluate raw historical temperature and precipitation against documented observations on common grid using area-weighted bias/RMSE, spatial correlation, monthly seasonal-cycle errors and classification agreement. Pre-register score normalization, weights, missing-data policy and thresholds before ranking. Candidate split: earlier historical training period and later non-overlapping validation period, exact dates pending data audit. Report selected sample sizes and test sensitivity to selection size; distinguish historical skill from future reliability. No assumed superiority.

## Resolution and downscaling
0.5° prototype; 1° or 0.5° evaluation depending on native grids; 0.1° candidate refined analysis; 0.01° optional selected atlas products only after verifying sources and resource cost. Use monthly additive temperature change and precipitation ratio as candidate delta method; specify handling of near-zero precipitation, interpolation, calendars and unit conversions before implementation. Do not treat interpolated pixels as new independent information.

## Diagnostics
Use common spatial mask and spherical cell area or documented equivalent. For valid paired members, change agreement = number changing relative to defined baseline / valid paired members. Modal class agreement = maximum class count / valid members; report ties and denominator. Specify whether baseline is common observation-based or model-specific; keep comparisons consistent. Report ensemble spread and uncertainty, not probabilities. T-only uses future T and baseline P; P-only reverses; T+P uses both future fields.

## Atlas
Public/basic and scientific/advanced modes; timeline, swipe comparison, clickable grid climate curves, model/SSP selector, transition/consensus layers and Meiyu Explorer. Advanced adds metadata, ensemble comparison, sensitivity and resolution. Data exports must be versioned and licensed. Static site prototype on GitHub Pages is a candidate; evaluate tiles/chunked storage for larger products.

## Schedule and deliverables
Weeks 1–2: source audit, environment, rule specification. Weeks 2–4: classifier and historical maps, website prototype, Meiyu literature. Weeks 4–6: CMIP6 evaluation and historical Meiyu. Weeks 6–9: future projections, agreement, sensitivity and Meiyu. Weeks 9–12: finer maps if feasible, site integration, report and reproducibility checks. Prioritize complete coarse-grid core science and monthly Meiyu; defer expensive high-resolution all-model and daily/mechanism work if needed.

## Open decisions
Exact datasets/versions, model eligibility and score weights, validation split, baseline compatibility, interpolation method, precipitation ratio safeguards, administrative mask, licenses, Meiyu region and daily definition. Novelty requires literature review.

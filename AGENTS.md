# Research agent instructions

Read README.md and docs/research_plan.md before changes; for Meiyu work also read docs/meiyu_research_plan.md. The researcher owns scientific decisions. Explain changes in Chinese unless asked otherwise; use clear English identifiers and comments where useful.

## Scientific integrity
- Never fabricate observations, model outputs, citations, test results, or completed experiments. Label synthetic fixtures and UI mock data conspicuously.
- Do not silently change classification thresholds, reference periods, regional masks, model screening criteria, scenario definitions, grid or downscaling methods. Propose changes with rationale and obtain researcher approval; log approved decisions.
- Record source URL/DOI, dataset version, access date, license, variable units, calendar, grid, model/member/experiment and processing steps. Never imply that a dataset has been downloaded or verified if it has not.
- Keep raw data immutable. Use relative paths, configuration files and deterministic commands; never commit credentials or large raw data.
- Distinguish observed historical climate, reconstructed estimates and conditional future projections. Ensemble agreement is not probability; sensitivity experiments are not causal attribution.
- Preserve missing data and report valid-member denominators. Use area weighting for geographic statistics. Never interpolate categorical climate codes as continuous values.

## Workflow
1. Inspect existing files and identify dependencies, assumptions and acceptance criteria.
2. Propose a small task and implement only its scope. Prefer readable Python, NumPy/xarray, documented functions and minimal dependencies.
3. Validate units, calendars, coordinate alignment, missing values and numerical edge cases. Use pytest and small synthetic fixtures before large downloads.
4. Report actual commands run, test results, outputs, limitations and unresolved questions. Update research_log.md for scientific decisions and data_catalog.md for sources.
5. Keep notebooks exploratory; move reusable logic to src/. Put generated artifacts in outputs/ or a documented export location.

## Website
Separate scientific calculations from presentation. Use versioned data manifests with period, scenario, model/ensemble, resolution, units, source, and missing-data semantics. Basic and advanced views share data. Show only available layers; clearly distinguish mock results. Do not present finer visual pixels as independent predictive information. Respect data licenses and attribution; do not publish unverified maps as research results.

## Scope and safety
No destructive operations, bulk downloads, paid services, deployment, license selection, or major dependency changes without approval. Do not claim tests passed unless run. Prefer small reviewable commits and document known blockers.

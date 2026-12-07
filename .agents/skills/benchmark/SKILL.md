---
name: benchmark
description: Compare watercourse bed elevation interpolation with D-HYDRO and assess numerical quality, runtime and memory use. Use when developing interpolation or rasterisation methods, comparing alternatives, investigating discrepancies or evaluating production resolution.
---

# Benchmark

Read AGENTS.md and the relevant benchmark issues and reference-data documentation.

1. Use independent D-HYDRO longitudinal bed elevations as the functional reference. Record model revision, route, branch boundaries, cross-section locations, units and vertical datum.
2. Compare at matching locations or distances. Where possible, use identical source cross-sections to isolate interpolation differences. Separate those differences from source-data and raster sampling effects.
3. Include representative endpoints, branch crossings, junctions and branches without local cross-sections where data permits. Preserve measured or supplied reference values and report missing or unmatched samples.
4. Provide plots and numerical summaries (for example signed bias, mean absolute error and maximum absolute error). Investigate outliers and record unacceptable or unexplained discrepancies without inventing acceptance thresholds.
5. Compare alternatives on the same inputs, grid, hardware and execution settings. Record resolution, area, runtime, peak memory and relevant versions; distinguish cold and warm runs where material.
6. Retain small redistributable fixtures and reproducible scripts, report limitations and document the chosen method. Do not claim nationwide scalability solely from a regional run.

When reference data cannot be redistributed, document how authorized contributors can regenerate it locally. Keep large inputs outside Git.

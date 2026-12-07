# Watercourse bed elevation grid

A standalone, MIT-licensed Python project for reconstructing watercourse bed elevations from cross-sections and producing a nationwide bed elevation raster for the Netherlands. Developed in collaboration with Deltares, with reuse in Waterlagen in mind.

## Scope

- Derive longitudinal bed elevations following D-HYDRO interpolation behaviour, including across branch (hydroobject) boundaries.
- Reconstruct watercourse beds within boundaries derived from BGT water bodies and supporting water bodies (`waterdeel` and `ondersteunendwaterdeel`).
- Combine reconstructed bed elevations with AHN-DTM to produce a nationwide grid.
- Deliver a grid at 10 × 10 m or finer, with ambitions of 1 × 1 m and ultimately 0.5 × 0.5 m.
- Provide reproducible code, documented inputs, tests and benchmark results suitable for handover to Deltares.

Water-stage-dependent wetted area and reproducing the full ISG functionality are outside the current scope.

## Inputs and architecture

The project consumes prepared files via configurable paths:

| Input | Purpose |
| --- | --- |
| HyDAMO-GKW | Watercourse centre lines and cross-sections |
| BGT water bodies and supporting water bodies | Watercourse boundaries |
| AHN-DTM, through VRT or GTI | Terrain elevations |

Waterlagen is used to prepare source data at D2Hydro, but is not a dependency of this project. The workflow must work with independently prepared inputs. See [#2](https://github.com/d2hydro/deltares_bodemhoogtegrid/issues/2) for the input contract.

Separate longitudinal interpolation from spatial sampling and production. Investigate existing [Xugrid](https://github.com/Deltares/xugrid) functionality and the raster-based prototype in [imod-python #1973](https://github.com/Deltares/imod-python/issues/1973#issuecomment-7383884964). Prefer the simplest suitable method; do not require an intermediate mesh without demonstrating its value.

## Roadmap

### Sprint 1 — Initial implementation and benchmark

Establish a working regional workflow for the Aa of Weerijs and compare longitudinal bed elevations with an independent D-HYDRO reference.

- [#1: Export the Aa of Weerijs D-HYDRO reference](https://github.com/d2hydro/deltares_bodemhoogtegrid/issues/1)
- [#2: Input contract for HyDAMO-GKW, AHN and BGT](https://github.com/d2hydro/deltares_bodemhoogtegrid/issues/2)
- [#3: Initial Aa of Weerijs bed elevation grid and D-HYDRO benchmark](https://github.com/d2hydro/deltares_bodemhoogtegrid/issues/3)

### Sprint 2 — Method refinement

Investigate and resolve unacceptable or unexplained differences from the reference. Benchmark suitable methods for numerical quality, runtime and memory use. Establish a defensible method and document its limitations before nationwide production.

### Sprint 3 — Nationwide production and handover

Produce and validate a nationwide grid at 10 × 10 m or finer. Assess feasibility at 1 × 1 m and 0.5 × 0.5 m; select the finest suitable production resolution based on the evidence. Deliver the reproducible workflow, grid, documentation, provenance and known limitations to Deltares.

## Development and collaboration

The project is at the initial setup stage; implementation and installation instructions will follow from Sprint 1. See [AGENTS.md](AGENTS.md) for contributor conventions and optional repository-local agent guidance. Use issues for design decisions and focused pull requests for implementation.

## Licence

The source code is licensed under the [MIT License](LICENSE). Input datasets and model-derived fixtures may have separate licensing and redistribution conditions.

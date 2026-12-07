# AGENTS.md

Read [README.md](README.md) for project scope and roadmap.

Maintainability and transferability to Deltares take precedence over brevity.

## Architecture

- Match D-HYDRO longitudinal interpolation behaviour, including across hydroobject boundaries.
- Investigate existing [Xugrid](https://github.com/Deltares/xugrid) functionality and [imod-python #1973](https://github.com/Deltares/imod-python/issues/1973) before developing algorithms.
- Keep source preparation, network interpolation, spatial sampling and production orchestration separable.
- Consume prepared datasets through configurable paths. Waterlagen must not be imported or required.
- Prefer the simplest solution that meets the requirements.

## Coding conventions

- Use English throughout, including comments, docstrings, tests and documentation.
- Organise function bodies into logical processing blocks, introduced by meaningful inline comments explaining purpose or reasoning.
- Write NumPy-style docstrings for every function and method, including private helpers. Document parameters, returns and relevant exceptions.
- Use descriptive identifiers and type annotations.
- Document hydrological and numerical assumptions, including relevant units, CRS, vertical datum, array dimensions and NoData handling.
- Keep the main computational workflow recognisable; extract helpers for clarity or reuse, not merely brevity.
- Review maintainability alongside correctness and performance.

## Workflows

- For implementation and review, follow [.agents/skills/contribute/SKILL.md](.agents/skills/contribute/SKILL.md).
- For numerical validation and performance assessment, follow [.agents/skills/benchmark/SKILL.md](.agents/skills/benchmark/SKILL.md).

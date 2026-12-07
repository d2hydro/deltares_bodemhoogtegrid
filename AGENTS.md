# AGENTS.md

## Project

Develop a standalone, MIT-licensed Python package for reconstructing and gridding watercourse bed elevations. The code must be transferable to Deltares and reusable by Waterlagen without depending on it. See [README.md](README.md) for scope and roadmap.

## Architecture

- Use D-HYDRO as the functional reference for longitudinal interpolation, including across hydroobject boundaries.
- Investigate existing Xugrid functionality and the prototypes in [imod-python #1973](https://github.com/Deltares/imod-python/issues/1973) before introducing new algorithms.
- Keep source preparation, network interpolation, spatial sampling and production orchestration separable. Read prepared input through configurable file paths; never import or depend on Waterlagen.
- Use BGT waterdelen and ondersteunende waterdelen to establish watercourse boundaries. Keep the 10 m target and 1 m / 0.5 m ambitions in mind; demonstrate performance before claiming scalability.
- Prefer the simplest working solution. Avoid speculative abstractions and dependencies.

## Coding conventions

Transferability and readability take precedence over brevity. Write code that a new contributor at Deltares can understand, verify and maintain without relying on the original author or an AI agent.

- Organise function bodies into logical processing blocks. Introduce each meaningful block with a short inline comment explaining its purpose, domain reasoning or non-obvious assumptions. Avoid comments that merely repeat individual statements.
- Use NumPy-style docstrings for all functions and methods, including private helpers. Document parameters, return values and relevant exceptions using the appropriate sections. Keep simple helper docstrings proportionate, but do not omit them.
- Document hydrological and numerical assumptions where they matter, including units, coordinate conventions, vertical datum, array dimensions, interpolation rules and NoData handling.
- Use descriptive English identifiers and type annotations. Keep the main processing workflow recognisable; extract helpers where they improve clarity or reuse, not simply to shorten functions.
- Write code comments, docstrings, tests and developer documentation in English. Keep comments and docstrings consistent with the implementation.
- Review readability and completeness of documentation alongside correctness and performance.

## Contributing

- Use readable Python, English identifiers and concise documentation. Follow existing formatting and testing conventions as they become established.
- Discuss consequential design choices in issues before implementation. Distinguish agreed requirements, suggestions and open decisions.
- Keep changes focused; add reproducible tests for changed behavior and document API, input contracts and important decisions.
- Compare interpolation against independent D-HYDRO reference data; distinguish source-data, interpolation and rasterization differences.
- Do not commit credentials, machine-specific paths, large source datasets or data without redistribution permission.
- Use focused branches and pull requests with a linked issue, a concise summary, verification results and remaining limitations. Request independent review for substantive changes.
- Do not merge or publish releases without authorization.

## Repository skills

Optional, self-contained guidance for human and AI contributors:

- [.agents/skills/contribute/SKILL.md](.agents/skills/contribute/SKILL.md): planning, implementation and review.
- [.agents/skills/benchmark/SKILL.md](.agents/skills/benchmark/SKILL.md): numerical comparison and performance reporting.

No external agent tooling is required.

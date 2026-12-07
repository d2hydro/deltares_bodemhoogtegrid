---
name: contribute
description: Guide contributors through focused changes to the bed elevation grid repository, from issue clarification and implementation to independent review and handover. Use for substantive code or documentation changes, design decisions and pull request preparation.
---

# Contribute

Read the root AGENTS.md, README.md, relevant issue and existing implementation/tests.

1. Establish the desired behaviour, agreed constraints and acceptance criteria. Separate facts, proposals and open decisions. Investigate existing code and upstream functionality before proposing new code.
2. For consequential changes, compare the simplest viable alternatives and discuss decisions that affect public behaviour, numerical results or handover. Keep routine implementation details local to the implementer.
3. Implement a focused change on a separate branch. Keep source preparation independent of the computational workflow. Add regression tests and update relevant documentation.
4. Run relevant checks and record what actually ran, including any skipped checks or unavailable data. Use the benchmark skill for numerical or performance changes.
5. Prepare a pull request linked to the issue with a concise summary, evidence, limitations and unresolved decisions. Obtain independent review for substantive changes; address findings or record agreed exceptions.

## Numerical implementation

- Prefer established NumPy, SciPy, Shapely and Xugrid functionality where appropriate. Introduce custom algorithms only when existing functionality is insufficient; explain the reason. Do not add a dependency merely to replace a few clear lines of code.
- Keep numerical processing explicit and traceable from input to output. Prefer straightforward functions and array operations over hidden mutable state, unnecessary class hierarchies and abstraction layers that obscure the computational workflow.
- In review, check whether a contributor unfamiliar with the code can follow the calculation, identify its assumptions and reproduce its results. Simplify unnecessary indirection without sacrificing correctness or demonstrated performance.

Keep durable decisions and reproducible evidence in the repository. Do not commit transient work notes, credentials, local paths or non-redistributable data. Do not merge or publish without authorization.

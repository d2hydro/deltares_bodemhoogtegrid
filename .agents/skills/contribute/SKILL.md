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

Keep durable decisions and reproducible evidence in the repository. Do not commit transient work notes, credentials, local paths or non-redistributable data. Do not merge or publish without authorization.

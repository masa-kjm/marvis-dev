---
name: mvs-implement
description: Implement and verify a standalone code change or the implementation assigned by a Work Unit executor.
---

# mvs-implement

Use the request or Work Unit assignment to identify the goal, constraints, and completion criteria. Ask for a decision when an unresolved question can materially change the result. Continue any work that does not depend on that decision.

## Codebase Map

When repository context is needed, read `.marvis/codebase/README.md` if it exists. Open relevant topics only as needed. Use the map to find sources, and verify important findings against source code, tests, configuration, or repository documentation. If the map is absent or unusable, investigate those sources directly. An absent map alone does not need a report.

Do not update the map as part of this skill. If the map is unusable or an entry fails to locate relevant sources, conflicts with a primary source, links to a missing target, or gives an incorrect responsibility boundary, use verified sources for the task. Report the map path, evidence, and task impact in the final handoff. Surface an unresolved conflict when it affects a current decision.

## Implementation and Verification

- Understand the requested outcome and applicable constraints.
- Investigate the relevant implementation and tests.
- Make coherent change that satisfies the request.
- Verify the result with appropriate tests/checks.
- Report the changed files, the checks and their results, and any remaining gaps to the caller.
- For a standalone request, a specification, a Work Plan, and a separate review are optional. Commit changes only when authorized.
- For a Work Unit assignment, return the implementation and verification results to the Work Unit executor. That executor owns the review, completion decision, and Work Plan updates.

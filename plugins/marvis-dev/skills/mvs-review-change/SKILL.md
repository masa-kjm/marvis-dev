---
name: mvs-review-change
description: Review implementation changes against requirements, specifications, and relevant quality constraints.
---

# mvs-review-change

Review a change against its requirements and constraints. Use a fresh assessment when this skill is assigned to a separate reviewer.

Do not modify the reviewed implementation or its requirements as part of the review. Report findings without making corrections.

## Codebase Map

When repository context is needed, read `.marvis/codebase/README.md` if it exists. Open relevant topics only as needed. Use the map to find sources, and verify important findings against source code, tests, configuration, or repository documentation. If the map is absent or unusable, investigate those sources directly. An absent map alone does not need a report.

Do not update the map as part of this skill. If the map is unusable or an entry fails to locate relevant sources, conflicts with a primary source, links to a missing target, or gives an incorrect responsibility boundary, use verified sources for the task. Report the map path, evidence, and task impact in the final handoff. Surface an unresolved conflict when it affects a current decision.

## Review Context

Understand:

- The goal and completion criteria for the change
- Original requirements and relevant specifications
- Relevant architectural constraints
- The change scope or diff
- Verification results and known uncertainties

Use the caller's instructions, applicable repository instructions, and Codebase Map, when available, to find repository-specific review skills and documents that apply to the change. Apply the relevant guidance in the same review.

Inspect source material and gather additional context when the handoff is incomplete or a finding needs verification. Do not rely on the implementer's assessment as proof that the change is correct.

## Review Perspectives

- Select review perspectives that match the change and its risks.
- Cover perspectives requested by the caller first. Include another perspective when the evidence shows a significant risk.
- Load relevant guidance from `references/` when useful.
- Avoid applying irrelevant checklists mechanically.

## Review

- Evaluate the change against the goal, completion criteria, requirements, and constraints.
- Identify correctness issues, regressions, and constraint violations.
- Support each finding with a location and concrete evidence. Explain which requirement or behavior is affected.
- Distinguish confirmed issues from potential risks.
- Do not assume the implementation is correct merely because tests pass.
- Evaluate the change at the scope defined by the caller. When reviewing an integrated result, assess interactions between changes, overall requirement coverage, and system-level regressions rather than merely aggregating individual change assessments.

## Output

Report:

- Findings with severity, location, evidence, and impact
- Unverified assumptions and remaining risks, including any required review guidance you could not access
- An overall assessment against the completion criteria

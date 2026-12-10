---
name: mvs-execute-task
description: Coordinate Work Units from a work plan, commit completed units when authorized, and verify the full task.
---

# mvs-execute-task

Execute a task from its Work Plan. Keep task-level requirements and completion criteria in view while coordinating Work Units. If the plan does not split the task into Work Units, execute the task as one unit.

The task executor manages dependencies, accepts Work Units, and decides whether the full task is complete.

## Codebase Map

When repository context is needed, read `.marvis/codebase/README.md` if it exists. Open relevant topics only as needed. Use the map to find sources, and verify important findings against source code, tests, configuration, or repository documentation. If the map is absent or unusable, investigate those sources directly. An absent map alone does not need a report.

Do not update the map as part of this skill. If the map is unusable or an entry fails to locate relevant sources, conflicts with a primary source, links to a missing target, or gives an incorrect responsibility boundary, use verified sources for the task. Report the map path, evidence, and task impact in the final handoff. Surface an unresolved conflict when it affects a current decision.

## Work Unit Loop

- Select the next Work Unit based on dependencies and shared files. Decide separately whether to delegate implementation and whether to delegate review. Delegate when a sub-agent provides a concrete benefit. Use `mvs-execute-work-unit` directly when keeping the work in this context, for example for small or closely related changes.
- Use the Work Unit as the default scope for delegation. When a portion can be implemented and verified independently, delegate that portion and keep responsibility for integration and Work Unit acceptance with the task executor.
- Give an executor the Work Unit definition, applicable task context and constraints, and completion criteria. Let the executor inspect additional context as needed.
- Evaluate the implementation, verification evidence, review findings, and unresolved issues. Resolve significant issues before accepting the unit.
- In the Work Plan, record the result and a brief reference to the evidence for each Work Unit completion criterion. Revise the plan when discoveries change the task or its Work Units.
- Commit a completed unit when commits are authorized for the task, as needed. Include only its intended changes and related Work Plan updates. If commits are not authorized, continue without creating one.
- Repeat for the remaining Work Units. Run units concurrently only when their changes can be isolated for review and commit.

## Task Completion

- Verify the integrated result against the original request, applicable specifications, and every task-level completion criterion.
- Use `mvs-review-change` for an independent assessment of the integrated result when it provides a concrete benefit. Give priority to independent review when an error would have a significant effect, especially for changes the task executor implemented. Provide the original request, applicable specifications, task-level completion criteria, full task change scope, and verification evidence.
- Focus the review on overall requirement coverage, cross-unit integration, architectural consistency, and system-level risks. Do not treat successful Work Unit reviews as sufficient evidence of task completion.
- Fix and verify gaps found during task-level validation. Commit resulting changes when authorized.
- In the Work Plan, record the result and a brief reference to the evidence for each task-level completion criterion. For Work Unit and task-level criteria, identify the checks that support the result, such as an implementer's check, an independent review, or an integration test. Refer to the same evidence when it supports more than one criterion.
- Record unmet criteria and remaining limitations in the Work Plan. Decide whether the task is complete and report the result with verification evidence.

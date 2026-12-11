# marvis-dev

## Purpose

The `marvis-dev` plugin contains reusable skills for development work.

- Keep skill instructions independent of Codex, Claude Code, Cursor, GitHub Copilot, and other agent tools.
- Keep settings for each tool in separate manifests and marketplace files.
- Use a layout that can adapt as agent tools change.

## Components

### Skills

#### Individual Skills

**[`mvs-map-codebase`](skills/mvs-map-codebase/SKILL.md):**
- A "Discovery Index" is created and updated for repository-specific knowledge.
- This reduces the amount of searching and reading that agents must perform to locate relevant context.
- The responsibility for determining the appropriate context and verifying the information used for decision-making still rests with the consumer.
- Do not establish fixed schemas, bloated checklists, or lists of mandatory topics.

**[`mvs-investigate-codebase`](skills/mvs-investigate-codebase/SKILL.md):**
- Answer repository questions with evidence that others can verify and reuse.
- Report proposed improvements to the Codebase Map when they can help future investigations.

**[`mvs-define-spec`](skills/mvs-define-spec/SKILL.md):**
- Help clarify user intent, evaluate requirements and design decisions against the repository, and define specifications suitable for subsequent planning and verification.

**[`mvs-manage-work-plan`](skills/mvs-manage-work-plan/SKILL.md):**
- Create and revise and verify a work plan with goals, limits, tasks, and completion criteria.

**[`mvs-implement`](skills/mvs-implement/SKILL.md):**
- Use the codebase map when available to implement and verify a standalone code change or an assignment.

**[`mvs-review-change`](skills/mvs-review-change/SKILL.md):**
- Review changes against its requirements, constraints and verification results.

#### Combination Skills

**[`mvs-execute-work-unit`](skills/mvs-execute-work-unit/SKILL.md):**
- Execute one Work Unit by coordinating implementation, verification, and review against its goal, constraints, deliverables, and completion criteria.

**[`mvs-execute-task`](skills/mvs-execute-task/SKILL.md):**
- Coordinate Work Units and take responsibility for the entire task.
- Decide when, what, and which agent should execute a given task (or whether to execute it oneself).

#### Skill Boundaries

- Each skill has a clearly defined set of responsibilities, along with specified required inputs and expected outputs.
- The responsibilities of an individual skill remain the same, regardless of whether it is invoked directly by a human or triggered by an orchestrator-type skill.
- Skills establish a contract—defining their purpose, constraints, and deliverables—while leaving the specific methods for investigation and execution to the agent’s discretion.
- When you need repository context, start at `.marvis/codebase/README.md` if it is available. Open relevant topics and verify important findings against primary sources. If the map is unavailable or unusable, use primary sources directly. Report map problems that affect the work to the caller. Use `mvs-map-codebase` to assess and make map updates.

## Workflow

Use the linked skill for its instructions and the diagrams to identify handoffs and decisions. An arrow shows a handoff or a next action. The caller or executor decides when to use a skill.

### Map Codebase Phase

Use [`mvs-map-codebase`](skills/mvs-map-codebase/SKILL.md) to maintain the Codebase Map from primary sources. The map helps other skills find which source to read next. Each consumer checks the facts it uses against those sources.

### Investigation Phase

Use [`mvs-investigate-codebase`](skills/mvs-investigate-codebase/SKILL.md) for a separate repository question when the caller needs the findings for a decision or for another task. Use the Codebase Map to find primary sources. Check the findings in those sources and cite the evidence in the report. If a map entry could save future search effort, give the caller the proposed entry and its sources. The caller can ask `mvs-map-codebase` to assess the proposal.

### Specification Definition Phase

Use [`mvs-define-spec`](skills/mvs-define-spec/SKILL.md) when the user requests specification or requirements work as a distinct task.

```mermaid
flowchart TD
  Caller["Caller"]
  SpecSkill["Define and validate the specification"]
  Ready{"Ready for planning?"}
  Handoff["Give the caller the specification"]
  Caller -->|Request or decisions| SpecSkill
  SpecSkill --> Ready
  Ready -->|Blocking decisions and who must make them| Caller
  Ready -->|Yes| Handoff
```

### Planning Phase

Use [`mvs-manage-work-plan`](skills/mvs-manage-work-plan/SKILL.md) to prepare and validate the Work Plan. During execution, revise and revalidate the plan when findings change its requirements, assumptions, or Work Units.

```mermaid
flowchart TD
  Caller["Caller"]
  PlanSkill["Prepare or revise and validate the Work Plan"]
  Execution(["Task Execution Phase"])

  Caller -->|Task requirements and context| PlanSkill
  PlanSkill -->|Validated Work Plan| Caller
  Caller -->|Work Plan| Execution
  Execution -->|Findings that require a plan revision| PlanSkill
```

### Task Execution Phase

Use [`mvs-execute-task`](skills/mvs-execute-task/SKILL.md) to execute the Work Plan. If the plan has no Work Units, execute the task as one unit.

```mermaid
flowchart TD
  Caller["Caller"]
  Executor["Task executor"]
  Next{"Can another Work Unit proceed?"}
  WorkUnit(["Work Unit Execution Phase"])
  Accept{"Does the task executor accept the Work Unit?"}
  Record["Record the Work Unit result and evidence in the Work Plan"]
  Verify["Verify the integrated result against task criteria"]
  Decide{"Does the task executor confirm completion?"}
  Fix["Fix task-level gaps"]
  Report["Record task evidence and unmet criteria in the Work Plan"]

  Caller -->|Work Plan| Executor
  Executor --> Next
  Next -->|Select a unit based on dependencies| WorkUnit
  WorkUnit -->|Result with evidence and unresolved issues| Accept
  Accept -->|Accepted| Record
  Accept -->|Corrections required and feasible| WorkUnit
  Accept -->|Unmet criteria cannot be resolved now| Record
  Record --> Next
  Next -->|No| Verify
  Verify --> Decide
  Decide -->|Complete| Report
  Decide -->|Task gaps can be fixed| Fix
  Fix --> Verify
  Decide -->|Incomplete| Report
  Report -->|Task result and verification evidence| Caller
```

- The task executor decides whether to delegate implementation and review separately. Continue work that can proceed while a Work Unit is blocked.
- Verify the integrated result against the original request, applicable specifications, and all task-level completion criteria. Use [`mvs-review-change`](skills/mvs-review-change/SKILL.md) for an independent task review when it provides a concrete benefit.
- Commit accepted Work Units and task-level fixes as needed within the scope of the authorization.

### Work Unit Execution Phase

Use [`mvs-execute-work-unit`](skills/mvs-execute-work-unit/SKILL.md) to carry out a Work Unit and report its result to the task executor.

```mermaid
flowchart TD
  TaskExecutor["Task executor"]
  Implement["Implement and run initial checks"]
  Verify["Verify the Work Unit against its criteria"]
  Review["Review the change"]
  Decision{"Does the Work Unit executor confirm completion?"}
  Record["Record progress in the Work Plan"]
  Report["Prepare the Work Unit report"]

  TaskExecutor -->|Work Unit definition with task context and constraints| Implement
  Implement -->|Changes with initial checks and gaps| Verify
  Verify -->|Change and verification results| Review
  Review -->|Findings and remaining risks| Decision
  Decision -->|Complete| Record
  Decision -->|Corrections required and feasible| Implement
  Decision -->|Incomplete| Record
  Record --> Report
  Report -->|Work Unit report| TaskExecutor
```

- The Work Unit executor can use [`mvs-implement`](skills/mvs-implement/SKILL.md) for implementation and initial checks. Use [`mvs-review-change`](skills/mvs-review-change/SKILL.md) for review. The executor can perform or delegate each activity.
- The Work Unit executor gives the reviewer the purpose, scope, criteria, and relevant evidence. The reviewer chooses what to inspect and returns findings, remaining risks, and an assessment. The Work Unit executor evaluates the findings and decides whether the unit meets its criteria. The task executor uses the report to decide whether to accept the unit and verifies the integrated result separately.
- Include the changed files, verification evidence, review findings, and unmet criteria in the Work Unit report.

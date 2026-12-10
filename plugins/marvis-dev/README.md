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
- Ensure the reproducibility, substantiation, and accumulation of knowledge for investigations. Used not only through explicit invocation but also at appropriate times (via automatic activation).
- Answer questions about the repository by providing evidence that others can verify and reuse, while referring to the codebase map.
- If, during the course of the investigation, Identify a need to update the codebase map (for instance, to make it easier to locate reliable repository information for future work) I will report it.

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

**[`mvs-execute-task`](../plugins/marvis-dev/skills/mvs-execute-task/SKILL.md):**
- Coordinate Work Units and take responsibility for the entire task.
- Decide when, what, and which agent should execute a given task (or whether to execute it oneself).

#### Skill Boundaries

- Each skill has a clearly defined set of responsibilities, along with specified required inputs and expected outputs.
- The responsibilities of an individual skill remain the same, regardless of whether it is invoked directly by a human or triggered by an orchestrator-type skill.
- Skills establish a contract—defining their purpose, constraints, and deliverables—while leaving the specific methods for investigation and execution to the agent’s discretion.
- These `mvs-*` skills use `.marvis/codebase/README.md` as an entry point when they need repository context. They open relevant topics as needed and check important findings against primary sources. If the map is unavailable, they inspect primary sources directly. They report concrete map problems in their handoffs without changing the map.

## Workflow

These diagrams show how agents can use the skills and their output. Subgraphs mark phases. Rounded nodes refer to other phases. Cylinders show stored repository content. Diamonds show decisions. Rectangles show callers, skills, and actions. Arrows show information transfer or the next action, as stated by their labels. An arrow does not start a skill automatically.

### Map Codebase Phase

```mermaid
flowchart TD
  subgraph Mapping["Map Codebase Phase"]
    Caller["Caller"]
    Sources[("Primary sources")]
    MapSkill["mvs-map-codebase"]
    Map[("Codebase Map<br/>Discovery Index")]
  end
  Consumers(["Other Phases"])

  Caller -->|Map request| MapSkill
  MapSkill -->|Investigates| Sources
  Sources -->|Repository facts| MapSkill
  MapSkill -->|Build / Update| Map
  Map -->|Navigation pointers| Consumers
  Consumers -->|Discover| Map
```

### Investigation Phase

```mermaid
flowchart TD
  subgraph Investigation["Investigation Phase"]
    Caller["Caller"]
    InvestigateSkill["mvs-investigate-codebase"]
    Sources[("Codebase Map / Primary sources")]
  end
  Mapping(["Map Codebase Phase"])

  Caller -->|Investigation Request| InvestigateSkill
  InvestigateSkill -->|Investigates| Sources
  Sources -->|Repository facts| InvestigateSkill
  InvestigateSkill -->|Findings with evidence| Caller
  Caller -->|Map request| Mapping
```

### Specification Definition Phase

```mermaid
flowchart TD
  subgraph Definition["Specification Definition Phase"]
    Caller["Caller"]
    Sources[("Codebase Map / Primary sources")]
    SpecSkill["mvs-define-spec"]
    Ready{"Ready for planning?"}
  end
  Planning(["Planning Phase"])

  Caller -->|Specification request| SpecSkill
  Sources -->|Relevant facts| SpecSkill
  SpecSkill -->|Draft and open decisions| Caller
  Caller -->|Decisions or corrections| SpecSkill
  SpecSkill -->|Validated specification| Ready
  Ready -->|No: decisions needed| Caller
  Ready -->|Yes: specification| Planning
```

### Planning Phase

```mermaid
flowchart TD
  subgraph Planning["Planning Phase"]
    Caller["Caller"]
    PlanSkill["mvs-manage-work-plan"]
  end
  Execution(["Execution Phase"])

  Caller -->|Specification| PlanSkill
  PlanSkill -->|Work Plan| Caller
  Planning -->|Work Plan| Execution
  Execution -->|Plan revision required| Planning
```

### Execution Phase

Execute by unit

```mermaid
flowchart TD
  subgraph Execution["Execution Phase"]
    Caller["Caller"]
    ExecuteWU["mvs-execute-work-unit"]
    Implement["mvs-implement"]
    Verify["Verify result"]
    Review["mvs-review-change"]
    Decision{"Completion Criteria<br/>Satisfied?"}
    Update["Update Work Plan"]
    Report["Report results"]
  end

  Caller -->|"Work Plan (by unit)"| ExecuteWU
  ExecuteWU -->|Implementation task| Implement
  Implement -->|Changed code| ExecuteWU
  ExecuteWU -->|Verification task| Verify
  Verify -->|Change and verification results| Review
  Review -->|Findings and risks| Decision

  Decision -->|No: fix required| ExecuteWU
  Decision -->|Yes: record progress| Update
  Update -->|Updated plan| Report
  Report -->|Work Unit results| Caller
```

- The executor can use `mvs-implement` for implementation and initial verification, either directly or through a delegate. Review uses `mvs-review-change` whether the executor performs or delegates it.
- Review
  - The Caller defines the purpose, scope, and necessary context for the review.
  - The Reviewer determines the review perspectives and investigative methods based on the purpose and associated risks.
  - The Reviewer provides findings (supported by evidence), residual risks, and an assessment. They do not make the final determination regarding the completion of the work.
- Orchestration and Completion
  - Each Orchestrator determines whether the scope under their oversight is complete, based on established completion criteria and supporting verification evidence.
  - The completion of a "Work Units" does not imply the completion of the entire "Task."
  - An assessment at the "Task" level is not merely an aggregation of "Work Unit" reviews; rather, it is a new, integrated assessment derived by evaluating the work against the original requirements and the task-level completion criteria.

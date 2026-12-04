# marvis-dev

## Purpose

The `marvis-dev` plugin contains reusable skills for development work.

- Keep skill instructions independent of Codex, Claude Code, Cursor, GitHub Copilot, and other agent tools.
- Keep settings for each tool in separate manifests and marketplace files.
- Use a layout that can adapt as agent tools change.

## Components

### Skills

Read the linked skill files for their full instructions.

**[`mvs-map-codebase`](skills/mvs-map-codebase/SKILL.md):**
- Maintain a codebase map in `.marvis/codebase/`.

**[`mvs-investigate-codebase`](skills/mvs-investigate-codebase/SKILL.md):**
- Answer a repository question with evidence that others can verify and reuse.

**[`mvs-define-spec`](skills/mvs-define-spec/SKILL.md):**
- Define or revise a specification when requested.

**[`mvs-manage-work-plan`](skills/mvs-manage-work-plan/SKILL.md):**
- Create and update a work plan with goals, limits, tasks, and completion criteria.

**[`mvs-implement`](skills/mvs-implement/SKILL.md):**
- Use the codebase map when available to implement and verify a standalone code change or an assignment from a Work Unit executor.

**[`mvs-execute-work-unit`](skills/mvs-execute-work-unit/SKILL.md):**
- Implement and verify one Work Unit.

**[`mvs-review-change`](skills/mvs-review-change/SKILL.md):**
- Review changes against requirements and test results.

The other `mvs-*` skills use `.marvis/codebase/README.md` as an entry point when they need repository context. They open relevant topics as needed and check important findings against primary sources. If the map is unavailable, they inspect primary sources directly. They report concrete map problems in their handoffs without changing the map.

The map uses short selection conditions to help readers choose the next source. It can point to feature and module entry points, verification procedures, and repository-specific tools when those pointers reduce search.

Use `mvs-investigate-codebase` as an optional step when findings need to support a later decision or be shared with another task. Keep routine checks in the current task. The caller can use a separate context for the investigation.

**Skill Boundaries:**

- Each skill has a clearly defined set of responsibilities, along with specified required inputs and expected outputs.
- The responsibilities of an individual skill remain the same, regardless of whether it is invoked directly by a human or triggered by an orchestrator-type skill.
- Skills establish a contract—defining their purpose, constraints, and deliverables—while leaving the specific methods for investigation and execution to the agent’s discretion.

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

### Specification Definition Phase

```mermaid
flowchart TD
  subgraph Definition["Specification Definition Phase"]
    Caller["Caller"]
    Sources[("Repository sources")]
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
    Implement["Implement change"]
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
  - The completion of a "Work Unit" does not imply the completion of the entire "Task."
  - An assessment at the "Task" level is not merely an aggregation of "Work Unit" reviews; rather, it is a new, integrated assessment derived by evaluating the work against the original requirements and the task-level completion criteria.

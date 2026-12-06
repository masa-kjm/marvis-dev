# Repository Overview

This repository contains reusable components for development harnesses. It currently contains only the marvis-dev plugin, but its scope may expand.
For repository navigation, see the [Codebase Map](../.marvis/codebase/README.md) if it exists.

## Design Principles

- Keep harness components independent of any particular agent platform, including Claude, Codex, and custom agents.
- Favor portable designs that can scale as language models improve, while avoiding overly complex or redundant structures that might hinder such adaptation.
- The system should not be locked into an orchestrator; humans must be able to intervene in the workflow flexibly.
- Managing repository information to ensure that accurate and appropriate context can be provided when needed
- Appropriately distinguish between what is left to the model and what is defined in Harness.
  - Things left to the model:
    - How to break things down
    - What to investigate
    - The order of implementation
    - Technical approach
  - What is guaranteed by Harness / Skill:
    - Goals are clearly defined
    - Context is traceable
    - Constraints are clearly defined
    - Deliverables are clearly defined
    - Completion criteria are verifiable
    - Work units are broken down where necessary
    - No specification requirements have been overlooked
    - No assumptions have been made regarding unclear points

## Documentation Style

- Do not insert line breaks within paragraphs solely to align text.
- Use "ASD-STE100 Simplified Technical English" for any documents or comments to be committed.
- `plugins/*/README.md` should describe the objectives we wish to achieve with the skill (the aspects that are less likely to change) since the skill implementation itself may evolve alongside advancements in LLMs.

## Development

- When modifying the `marvis-dev` plugin, first consult `plugins/marvis/dev/README.md`. Update it if necessary.

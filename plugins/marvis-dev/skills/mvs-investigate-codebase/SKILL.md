---
name: mvs-investigate-codebase
description: Answer a repository question with evidence that others can verify and use in later work. Use for a separate investigation when the caller needs to use the findings in a decision or share them with another task.
---

# mvs-investigate-codebase

Use the caller's question, repository state, and relevant constraints to set the scope. Prefer a separate context when the caller can pass the necessary facts and constraints to it. The caller selects the context and decides what action to take based on the findings.

Start with `.marvis/codebase/README.md` if it is available. Use the map to find relevant primary sources and verify findings in those sources. Search the primary sources directly if the map is missing, incomplete, or incorrect.

Answer the question and cite the file and line or symbol that supports each important claim. Distinguish verified facts from inferences. State the scope of the checks and any gaps that could change the answer. Identify the revision and any relevant local changes when they affect later verification. Choose a format that fits the question.

If a map entry could make stable repository information easier to find in future tasks, give the caller the proposed entry point, its primary sources, and the search it could save. The caller can pass this feedback to `mvs-map-codebase` for an independent decision. Keep the investigation read-only.

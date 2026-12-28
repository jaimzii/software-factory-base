# Stage: product-spec

Worker: foreman.

Inputs: The owner direction, triage assessment, existing rulings in Decisions Log and factory governance.

Outputs: Spec doc in vault spec_docs (TASK-<number>.md) with front-loader, requirements, in scope, out of scope, user story, acceptance criteria the foreman will verify, assignee model rationale.

Gate: none to enter. Exit when requirements are locked enough that a tech spec can trace to them line by line. Open product decisions go to the owner before tech-spec, not during build.

Rules: product rulings already made by the owner are requirements, not suggestions. Name them explicitly so the tech spec cannot quietly override them.

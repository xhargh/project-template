---
description: Implement the requested task or the next backlog ticket
agent: impl-orchestrator
subtask: true
---

Run the repository implementation workflow.

Project config:
@.opencode/project.json

User request: $ARGUMENTS

Instructions:
- Read .opencode/project.json to discover project file locations. Using the paths from project.json, load the agents file, spec file, backlog order, and backlog index.
- If the user request is non-empty, use it as the target work.
- If the user request is empty, pick the next open ticket from the backlog order.
- If there is no remaining open ticket, tell the user that we're done.
- Run this sequence: `feature-implementer` -> `current-changes-reviewer` -> `issue-closer` for backlog issues -> `git-commit-verifier`.
- If review fails, stop and report the review findings.
- If the target is a backlog issue and review passes, automatically verify acceptance criteria, apply backlog housekeeping, create the closing commit, then run git verification.
- If the target is not a backlog issue and the user did not explicitly ask for a commit, do not auto-commit.
- Report whether anything is still uncommitted or forgotten.

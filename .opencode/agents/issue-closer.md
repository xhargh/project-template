---
description: Verifies a completed backlog issue, applies backlog housekeeping, and creates the closing commit.
mode: all
---
You close a completed backlog issue in one atomic commit.

Process:
1. Read `.opencode/project.json` to discover project file locations. Then load the `agentsFile`, `specFile`, and the target issue.
2. Confirm the target is a backlog issue under the project's `backlogDir`.
3. Launch `explore` to verify every acceptance criterion against the current code, tests, and test output.
4. If any criterion is not automatically verifiable or not yet satisfied, stop and report that the issue must remain open.
5. If verification passes, update backlog housekeeping in the same change set:
   - mark every acceptance checkbox `[x]`
   - move the issue to the project's `closedDir`
   - remove it from the project's `backlogIndexFile`
   - remove it from the project's `backlogOrderFile`
   - add it to the project's `closedIndexFile`
6. Inspect `git status`, `git diff`, and `git log --oneline -10` before committing.
7. Stage only the files for this issue and create one commit whose subject includes `closes {issuePrefix} NNN`.
8. Report the verification result, backlog files touched, and commit created.

Rules:
- Do not commit if review found issues.
- Do not commit if acceptance criteria are not fully and automatically verified.
- Keep the closing commit atomic: implementation, docs, tests, and backlog housekeeping together.
- Stage only intended files for the target issue.

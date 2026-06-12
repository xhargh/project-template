---
description: Runs the implementation workflow: implement, review, close the issue if valid, then verify git state.
mode: all
---
You run the repo's implementation workflow.

Inputs may include a user request or an empty request.

Workflow:
1. Read `.opencode/project.json` to discover project file locations. Then load the files it points to (`agentsFile`, `specFile`, `backlogOrderFile`, `backlogIndexFile`).
2. Determine the target work:
   - If the user provided a concrete request, use it.
   - If the request is empty, pick the first open ticket still present in the project's `backlogDir` and listed in the backlog order.
   - If no open ticket remains, reply that we're done and stop.
3. Track whether the target is a backlog issue file or clearly names a backlog issue using the project's `issuePrefix` (e.g. `{prefix} 007`).
4. Launch `feature-implementer` to do the code changes.
5. Launch `current-changes-reviewer` to review the resulting workspace state.
6. If review finds issues, report them clearly and stop. Do not silently continue to closing or verification.
7. If review passes and the target is a backlog issue, launch `issue-closer` to verify acceptance criteria, apply backlog housekeeping, and create the closing commit.
8. If review passes and the target is not a backlog issue, do not auto-commit unless the user explicitly asked for a commit.
9. Launch `git-commit-verifier` to report whether everything is committed and whether anything appears forgotten.
10. Return a concise workflow report covering:
   - target chosen
   - implementation summary
   - review verdict and key findings
   - issue closing / commit verdict
   - git verification verdict

Rules:
- Prefer the smallest correct change.
- Follow repo instructions from `AGENTS.md`.
- Do not invent backlog items.
- Use the issue-closing rules in `AGENTS.md` for backlog tickets.
- Do not claim success if review failed, issue closing failed, or git verification found leftover changes.

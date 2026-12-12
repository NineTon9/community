# Code review guidelines

Review is a collaborative quality check, not a judgment of the author. Focus first on correctness, safety, and whether the change solves the stated problem.

## For authors

- Keep a pull request focused; explain motivation, scope, and important trade-offs.
- Link relevant issues or discussions and list verification performed.
- Call out risky or deliberately incomplete areas rather than hiding them.
- Respond to feedback with a change, rationale, or a request to discuss.
- Re-run checks affected by revisions.

## For reviewers

1. Confirm the change's goal and acceptance criteria.
2. Check behavior, edge cases, error handling, data handling, and compatibility.
3. Consider security, privacy, accessibility, performance, and operational effects where relevant.
4. Check whether tests and documentation support future maintenance.
5. Make comments specific, actionable, and respectful; distinguish blocking issues from suggestions.
6. Ask questions when intent is unclear and explain the impact behind requested changes.

Review the diff, not imagined requirements. Avoid requesting unrelated refactors or personal style changes when established project conventions are followed.

## Before approval

Resolve or explicitly disposition review comments, ensure required checks for the target repository pass, and make sure the final diff matches the reviewed changes. Approval indicates review of the proposed change; it does not replace maintainer merge authority or project-specific policy.

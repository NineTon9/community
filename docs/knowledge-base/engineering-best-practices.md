# Engineering best practices

Use these practices as a starting point and adapt them to a project's risk, users, and constraints.

## Plan intentionally

- Make requirements and acceptance criteria observable.
- Identify assumptions, dependencies, and explicit non-goals.
- Split work into changes that are independently understandable and reviewable.

## Build for clarity

- Prefer simple, explicit behavior over cleverness.
- Keep interfaces and responsibilities cohesive.
- Validate input and define failure behavior at boundaries.
- Avoid unnecessary dependencies and hidden global state.
- Make compatibility and migration implications visible.

## Protect people and systems

- Collect and retain only the data the feature needs.
- Apply least privilege and safe defaults.
- Keep secrets out of source, logs, screenshots, and examples.
- Use authorized, non-production environments for testing unless permission is explicit.
- Consider accessibility and user privacy as product requirements.

## Verify and operate

- Test important behavior, boundaries, and failure modes.
- Prefer deterministic tests with synthetic fixtures.
- Automate repeatable checks where doing so is reliable.
- Log enough to diagnose failures while sanitizing sensitive values.
- Document setup, operation, recovery, and limitations that contributors need.

## Finish the work

Update related documentation, inspect the complete diff, remove temporary artifacts, and state what was and was not verified. See [code review](code-review.md) and [documentation standards](documentation-standards.md).

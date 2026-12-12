# Backend

Backend work includes APIs, data stores, background processing, and server-side behavior. No particular backend stack is prescribed by this community handbook.

## Interfaces and data

- Define API contracts, validation rules, error shapes, and compatibility expectations.
- Validate inputs at trust boundaries and authorize each operation against the intended actor and resource.
- Use explicit data ownership, constraints, and migration plans.
- Make retries and duplicate requests safe where the operation requires it.
- Avoid exposing secrets, internal stack traces, or unnecessary personal data in responses and logs.

## Reliability and safety

- Set appropriate timeouts and bound resource-intensive operations.
- Handle dependency failures deliberately; expose useful, sanitized diagnostics.
- Apply least privilege to service identities and database access.
- Use synthetic data in tests and examples; protect production data.
- Document backup, recovery, and migration behavior when a service persists important state.

## Verification

Test contracts, validation, authorization boundaries, expected failure cases, and data changes. Keep tests isolated and avoid depending on live third-party services unless the project explicitly requires an integration test.

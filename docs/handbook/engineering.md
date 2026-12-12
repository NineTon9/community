# Engineering

Engineering connects product intent, system design, implementation, and operation. Apply these practices in context; record meaningful trade-offs rather than treating a checklist as a substitute for judgment.

## Design and implementation

- Understand the problem and constraints before selecting a tool or architecture.
- Prefer the simplest design that meets stated functional, quality, and operational needs.
- Define clear module boundaries, interfaces, ownership of data, and failure behavior.
- Validate untrusted input at system boundaries and make errors observable and actionable.
- Consider accessibility, privacy, security, performance, and maintainability throughout design.
- Keep dependencies purposeful and review their maintenance, licensing, and update posture.

## Quality

Use automated checks appropriate to the selected stack: formatting, static analysis, tests, and build or packaging checks. Test important user-visible behavior and meaningful failure cases. Keep tests deterministic and use synthetic data.

## Decisions

For a consequential or hard-to-reverse choice, record the context, options, decision, consequences, and revisit triggers in a short architecture decision record. Do not invent a stack or standard where a project has not chosen one.

See [engineering best practices](../knowledge-base/engineering-best-practices.md), [code review](../knowledge-base/code-review.md), and [documentation standards](../knowledge-base/documentation-standards.md).

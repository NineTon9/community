# DevOps

DevOps brings development and operations together through reliable delivery, observable services, and repeatable infrastructure. Apply practices proportionate to a project's actual operational risk.

## Delivery

- Automate repeatable validation and release steps when automation is appropriate.
- Keep environment configuration explicit and separate from source code.
- Protect credentials with approved secret storage and least-privilege access.
- Review changes to infrastructure and deployment configuration like application code.
- Make deployments traceable and define a rollback or recovery path for risky changes.

## Operations

- Record what needs to be monitored and what action an alert should prompt.
- Use structured, sanitized logs; avoid credentials and unnecessary personal data.
- Bound retries, timeouts, and resource use.
- Document service dependencies, operational procedures, and data recovery needs.
- Test recovery procedures safely; do not experiment on systems without authorization.

Do not assume NineTon9 has a specific cloud provider, deployment pipeline, or production service unless a repository explicitly documents it.

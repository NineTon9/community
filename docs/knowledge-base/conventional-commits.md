# Conventional Commits

Conventional Commits is a convention for making commit history easier to scan and automate. Confirm the target repository uses it before treating it as required.

## Format

```text
<type>[optional scope][!]: <description>

[optional body]

[optional footer(s)]
```

- **type** describes the change, such as `feat`, `fix`, `docs`, `test`, `refactor`, `build`, `ci`, or `chore`.
- **scope** is optional and identifies a relevant area, such as `docs` or `api`.
- **description** is concise and starts with a clear action or outcome.
- `!` marks a breaking change; a `BREAKING CHANGE:` footer can explain migration impact.
- A body or footer is useful when context, issue references, or compatibility information is needed.

## Examples

```text
docs: add Linux setup instructions
feat(search): support filtering by topic
fix!: reject invalid configuration

BREAKING CHANGE: the configuration key `host` is now required.
```

These are illustrative examples, not claims about existing NineTon9 features. Use one coherent change per commit when practical. Do not include secrets or sensitive data in commit messages.

# Responsible security reporting — proposal

> **Status: Proposal for team approval.** The team must confirm the reporting route, triage ownership, and response expectations before adopting this process.

## Do not disclose vulnerabilities publicly

Do not post vulnerability details, proof-of-concept material, credentials, or sensitive logs in public issues, discussions, pull requests, or chat. Do not test systems or data without authorization.

## Suggested reporting route

1. Check the affected GitHub repository's **Security** tab for **Report a vulnerability**. If the private reporting option is available, use it.
2. If it is unavailable, use only a private security contact that the repository's maintainers have explicitly published and verified.
3. This community draft does not designate a security email or alternate private contact. If neither route exists, ask in a public issue or discussion only for a secure reporting route; disclose no vulnerability details. Wait for a verified private route before sharing sensitive information.

This document does not enable GitHub private vulnerability reporting or change any organization settings.

## Suggested report contents

Share only the minimum sanitized information needed: affected repository and version or commit, a concise impact description, prerequisites, safe reproduction steps using synthetic data, expected versus observed behavior, and a possible mitigation. Do not include live credentials or unnecessary personal data.

## Suggested coordinated handling

The team should designate a triage owner and alternate, acknowledge reports when practicable, assess scope and impact privately, coordinate remediation with the reporter, and agree on disclosure timing and attribution. Do not promise response deadlines until the team adopts them and has capacity to meet them.

If a secret is exposed, the authorized owner should revoke or rotate it promptly and assess potential access. Removing a file or adding an ignore rule does not remove a secret from version history.

## Questions for approval

- What verified private reporting routes are supported for each repository?
- Who triages, remediates, and approves disclosure?
- What response targets are realistic?
- How should conflicts of interest and urgent cases be handled?

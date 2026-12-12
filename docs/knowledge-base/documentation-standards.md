# Software documentation standards

Documentation is part of the product. It should help the intended reader complete a task, understand a decision, or operate a system without relying on undocumented assumptions.

## Write for a reader and task

- State audience, purpose, and scope near the beginning.
- Prefer direct language, descriptive headings, and short task-oriented sections.
- Explain prerequisites before commands and expected results after them.
- Define acronyms and avoid unexplained internal jargon.
- Separate current facts, recommendations, assumptions, and proposals.

## Keep instructions safe and reproducible

- Show exact commands only when they are appropriate for the documented platform.
- Explain destructive, privileged, or data-changing commands and their scope.
- Use placeholders for configuration; never include real credentials or private data.
- Identify versions and platform limits when they affect correctness.
- Include error handling and recovery guidance where useful.

## Structure and links

- Use one top-level heading per document and headings in a logical hierarchy.
- Prefer relative links for documents inside this repository and descriptive link text.
- Verify local links after moving or renaming files.
- Use tables for genuinely comparative information, not long paragraphs.
- Provide alt text for meaningful images and do not rely on color alone.

## Maintain accuracy

- Update related documentation when behavior or process changes.
- Add dates or version context to time-sensitive instructions.
- Remove stale material rather than preserving conflicting procedures.
- Do not fabricate people, roles, decisions, events, achievements, or project status.
- Mark governance material as a proposal until the team approves it.

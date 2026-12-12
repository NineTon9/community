# Git and GitHub guide

Use Git to make reviewable changes and GitHub to discuss, review, and merge them. These steps are guidance for this repository; follow the target project's own contribution instructions when working elsewhere.

## One-time identity

Configure the name and email recorded in your commits:

```sh
git config --global user.name "Your Name"
git config --global user.email "your-verified-github-email@example.com"
```

Check the result with `git config --global --list`. Do not put access tokens, passwords, or private keys in Git configuration or repository files.

## Start a focused branch

Update your local default branch before beginning. The community repository's default branch is `main`.

```sh
git switch main
git pull --ff-only
git switch -c docs/short-description
```

If you are contributing from a fork, add the original repository as an `upstream` remote and follow GitHub's fork workflow. Do not push directly to the shared default branch.

## Make a reviewable change

```sh
git status
git diff
git add path/to/changed-file.md
git diff --cached
git commit -m "docs: clarify contributor setup"
```

Stage only files related to the change. Inspect both unstaged and staged diffs before committing. Use the [Conventional Commits guide](../knowledge-base/conventional-commits.md) for message structure.

## Publish and open a pull request

```sh
git push -u origin docs/short-description
```

Open a pull request against `NineTon9/community` on GitHub. Include the problem, summary, relevant links, and verification performed. Mark it as a draft if feedback is useful before it is ready to merge. Request review from the appropriate maintainers without assigning unverified roles.

After review, make requested changes on the same branch, inspect the updated diff, and push again. Do not force-push a branch others may be using without coordination.

## Keep your branch current

When the base branch changes, fetch and integrate updates using your team's preferred merge or rebase workflow. For an individual topic branch:

```sh
git fetch origin
git rebase origin/main
```

If a conflict appears, resolve it deliberately, run `git status`, and inspect the resulting diff before continuing. Ask for help rather than discarding work you do not recognize.

## Discussions, issues, and pull requests

- Use [Discussions](https://github.com/NineTon9/community/discussions) for questions, ideas, and open-ended collaboration.
- Use an issue when there is a specific actionable task or problem; check the target repository for its issue templates.
- Use a pull request to propose a concrete change and request review.
- Keep security reports and private information out of public issues and discussions. Follow the [security reporting proposal](../governance/security.md).

## Useful inspection commands

```sh
git status --short
git diff
git diff --cached
git log --oneline -5
```

## Recover carefully

Before any reset, restore, or history-rewriting command, inspect `git status` and make a backup of uncommitted work. These commands can discard changes; do not run them just to make the working tree look clean. Never overwrite another contributor's work without coordination.

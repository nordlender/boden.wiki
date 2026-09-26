# Contributing

## Commits

All commits use the [Conventional Commits](https://www.conventionalcommits.org/) format.

## Worktrees & PRs

Work is generally done on separate git worktrees, one per feature area — e.g. one worktree for reservation, one for cart, and so on. If a single set of related features belongs to one worktree, continue there rather than branching out unnecessarily.

Worktrees can also branch off an *existing* worktree for a minor work item or a follow-on feature. For example: if there's a functioning cart page and someone wants to add a new feature on top of it, open a new PR for that feature branching off the cart worktree/branch, rather than off `main`.

## Task tracking

See [[Task Tracking|Task-Tracking]] — work items go through GitHub issues, not a `TASKS.md` file.

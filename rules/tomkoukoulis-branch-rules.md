Note: Tom added these rules

## 0. Before you create the worktree: ask who the work is for

  Before you create a worktree or a branch, work out which teammate asked for the work:

  - If the user's first name is Tom or Francesco, that is the teammate. Use their GitHub login and `--author` value from CLAUDE.md: `tomkoukoulis` for Tom, `mjs2020` for Francesco.
  - For anyone else, ask the user for their GitHub login and full name, and for their `users.noreply.github.com` address if they are not in CLAUDE.md's list.

  The GitHub login sets the branch prefix in section 1.

## 1. Git branch names

  Create new branches in this format:

  `<teammate's github login>/<YYYYMMDD>/<issue-no-><N-><task>`
  
  - `<teammate's github login>`: the GitHub login of the teammate who asked for the work, for example `tomkoukoulis`.
  - `<YYYYMMDD>`: today's date, for example `20261130`.
  - `<issue-no>`: the GitHub issue number the work is for, for example `50`. If the work doesn't relate to an issue use `no-issue-`.
  - Branch prefix: the combination of the teammate's login, date, and issue number (or `no-issue-`).
  - `<N->`: only when a branch with the same branch prefix already exists. Start at `2` and increment for each subsequent branch with the same branch prefix. There is never a `1`.
  - `<task>`: a short lowercase description of the task, words joined by hyphens.

  Before creating a branch, list existing branches that start with `<teammate's github login>/<YYYYMMDD>/` (local and `origin`), and determine the next N for the matching branch prefix. Set the new N to 1 greater than the highest existing N, or to 2 if the only existing branch with that prefix has no N, or omit it if no branch with that prefix exists.

## 2. Stacking on an open branch

  CLAUDE.md says to create the worktree from `origin/main`, rebase on `origin/main`, and open the pull request against `main`. Name the branch by section 1 in every case, even when CLAUDE.md's example shows `<task>` without a format.
  If the work changes a branch that has an open pull request, stack on that branch instead:

  - Create the new branch from the parent branch: `git worktree add .claude/worktrees/<task> -b <branch> origin/<parent-branch>`.
  - Before you start, run `git fetch origin` and `git rebase origin/<parent-branch>`, instead of rebasing on `origin/main`.
  - Open the pull request against the parent branch: `gh pr create --fill --base <parent-branch>`, so it only shows its own commits.

  When the parent pull request is merged, the child pull request must move to `main`:

  - If GitHub has not already retargeted it, run `gh pr edit <child-pr> --base main`.
  - Rebase the child onto `main` without the parent's commits: `git rebase --onto origin/main <parent's last commit>`, then `git push --force-with-lease`.

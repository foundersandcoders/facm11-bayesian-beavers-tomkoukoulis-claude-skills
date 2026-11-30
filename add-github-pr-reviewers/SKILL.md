---
name: add-github-pr-reviewers
description: When asked to add reviewers on Founders-and-Coders/Meet_Me_Halfway, send one request per reviewer; batching and `gh pr edit --add-reviewer` dropped reviewers there. For other orgs and repos, feel free to use any method, but always verify that all reviewers have been added to the PR.
---

# Add GitHub PR Reviewers

## Steps

1. **Check the PR is open:** `gh pr view <n> --json state --jq .state`. If not `OPEN`, stop and tell the user.
2. **Record current reviewers:**
   `gh api repos/<owner>/<repo>/pulls/<n>/requested_reviewers --jq '[.users[].login]'`
3. **Request each reviewer, one POST each:**
   ```bash
   gh api -X POST repos/<owner>/<repo>/pulls/<n>/requested_reviewers -f "reviewers[]=<login>" --silent
   ```
   Each POST adds to the existing reviewers. Do not re-send the ones from step 2.
4. **Verify:** repeat the GET from step 2. Every earlier and new login must be listed. If one is missing, POST that login alone and verify again.

Reviewers are GitHub logins. If the user gives a display name, ask for the login. Do not guess it.

For teams, use `-f "team_reviewers[]=<slug>"` and verify with the `teams` key.

## Report

The PR URL, the reviewers now requested (logins), and any login that could not be added, with the error.
